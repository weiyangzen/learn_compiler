# Research: sources/linux/tools/perf/perf-archive.sh

## Purpose

`perf-archive.sh` packages build-id referenced debug files from a perf data file into a tarball, optionally including the perf.data file itself, and can unpack those archives into `~/.debug`.

## Important APIs/Data Structures

- Variables: `PERF_DATA`, `PERF_SYMBOLS`, `PERF_ALL`, `ALL`, `UNPACK`, `EXCLUDE_BUILDIDS`, `PERF_BUILDID_DIR`, `BUILDIDS`, and `MANIFEST`.
- Options:
  - `--all` packages `perf.data` plus a nested debug-symbol tarball.
  - `--unpack` extracts an archive.
  - `--exclude-buildids <file>` removes selected build ids from the symbol archive.
- Uses `perf buildid-list -i <data> --with-hits` to discover required build ids.

## Control Flow

Argument parsing sets packaging or unpacking mode. In unpack mode, the script either uses the provided target archive or searches the current directory for one matching `perf*.tar.bz2`, detects `perf.all` archives with a nested `perf.symbols.tar.bz2`, prompts before overwriting local files, and extracts debug symbols into `~/.debug`. In packaging mode, it resolves `PERF_BUILDID_DIR`, writes build ids to a temporary file, optionally filters them through an exclude list, builds a manifest containing both `.build-id` symlink paths and resolved target paths relative to the build-id directory, then creates either `perf.data.tar.bz2` or `perf.all-<host>-<date>.tar.bz2`.

## Dependencies

- Requires bash, `perf`, `grep`, `cut`, `readlink`, `mktemp`, `tar`, `hostname`, `date`, `comm`, `find`, `ls`, and `~/.debug` layout.
- Depends on perf build-id cache conventions under `.debug/.build-id`.
- Uses bzip2-compressed tar archives through `tar cjf` and `tar xvf`.

## Integration Points

- Installed or invoked as `perf archive`.
- Consumes `PERF_BUILDID_DIR` from perf when set, defaulting to `~/.debug/`.
- Produces archives meant to be unpacked on another machine before running `perf report`.

## Risks

- Several variable expansions are unquoted, so paths containing whitespace can break packaging or extraction.
- Unpack mode can prompt interactively, which is awkward for automation.
- The script assumes exactly one nested `perf.symbols.tar.bz2` for `--all` archives.
- Temporary files are cleaned on normal paths but not via a trap, so abrupt termination can leave them behind.

## Test/Build Signals

- `perf archive` should create `<perf.data>.tar.bz2` when build ids are present.
- `perf archive --all` should create `perf.all-<hostname>-<timestamp>.tar.bz2` containing perf.data and `perf.symbols.tar.bz2`.
- `perf archive --unpack <archive>` should extract debug files into `~/.debug`.
- Empty or fully excluded build-id lists should produce explicit errors.
