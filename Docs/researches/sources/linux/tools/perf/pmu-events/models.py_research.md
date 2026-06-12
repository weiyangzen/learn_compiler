# Research: sources/linux/tools/perf/pmu-events/models.py

## Purpose
`models.py` maps CPU ID strings to PMU event model names by reading architecture `mapfile.csv` files. It is a small helper for selecting model directories.

## Important APIs and Data Structures
`main()` contains helper functions `dir_path()`, `find_archs()`, `find_mapfiles()`, and `find_cpuids()`. The important data is the mapfile rows, where the CPU ID regex is read from column 0 and the model name from column 2.

## Control Flow
The script validates the starting directory, finds matching architecture directories, collects each `mapfile.csv`, converts POSIX `[[:xdigit:]]` syntax into Python-compatible character classes, matches requested CPU IDs, and prints comma-separated model names.

## Dependencies
It uses `argparse`, `csv`, `os`, `re`, and typing `List`. It depends on the PMU events directory layout and mapfile CSV schema.

## Integration Points
The output can be passed to generators such as `jevents.py` or other perf build scripts that accept model filters.

## Risks
Only `[[:xdigit:]]` is translated from POSIX regex syntax, so other POSIX character classes would not work. It skips the first non-comment row through a `first` sentinel, so malformed headers or empty files can produce unexpected omissions.

## Test and Build Signals
Useful checks are running it against known `mapfile.csv` entries and confirming expected model names. Build integration is indirect through scripts that use generated model filters.
