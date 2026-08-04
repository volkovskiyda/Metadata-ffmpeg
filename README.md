## Metadata ffmpeg

### **Description:**
Writes episode metadata into video files and renames them to a consistent scheme, using `ffmpeg`
stream copy so nothing is re-encoded.

Each input file is probed for its embedded `title` tag, fuzzy-matched against a plain text episode
list, and written out with `artist`, `title`, `date`, `comment` and `description` metadata set.
Matching uses `difflib.get_close_matches`, so titles that differ slightly between the source files
and the episode list still line up.

Output files are named `{ARTIST}.{S00E00}.{Episode.Title}.mkv`.

### **Episode list format:**
Episodes live in `{BASE_PATH}/data/{SEASON}.md` as repeating three-line blocks separated by a blank
line — see [`S01.example`](S01.example):

```
S01E01 - Episode title
20250101
Episode description
```

The [`prompt`](prompt) file contains the instruction used to reformat a raw episode listing into
this layout with an LLM.

### **Configuration:**
Copy `.env.example` to `.env` and fill it in:

| Variable | Description |
| --- | --- |
| `ARTIST` | show name, used in the filename and the `artist` tag |
| `SEASON` | season key, matches the episode list filename, default `S01` |
| `BASE_PATH` | root containing `data/` and `output/`, default `.` |

### **Layout:**
```
{BASE_PATH}/data/{SEASON}/     source video files
{BASE_PATH}/data/{SEASON}.md   episode list
{BASE_PATH}/output/{SEASON}/   tagged and renamed output
```

### **Run with Docker:**
```bash
docker run --rm --env-file .env \
  -v /path/to/data:/data \
  -v /path/to/output:/output \
  ghcr.io/volkovskiyda/metadataffmpeg
```

### **Run locally:**
```bash
pip install -r requirements.txt
python main.py
```

Requires `ffmpeg` on `PATH`.
