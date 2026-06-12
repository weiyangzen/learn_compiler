# Research: sources/libtool/build-aux/edit-readme-alpha

## Purpose
This shell script rewrites the first README paragraph during alpha-release packaging so the distributed text explicitly describes the build as an alpha testing release instead of a normal release.

## Important APIs/data structures
- `func_fatal_error()`: local fatal helper that prefixes diagnostics with the script name and exits non-zero.
- Shell variables `EXIT_SUCCESS`, `EXIT_FAILURE`, `progpath`, and `progname` control exit semantics and diagnostics.
- External tools used directly: `sed`, `wc`, `mv`, `rm`, and `test`.

## Control flow
The script iterates over every filename passed on the command line. For each file it first skips non-writable files, treating that as a likely `make distcheck` context. It then checks whether the alpha paragraph is already present, and separately verifies that the original three-line paragraph still matches the expected README text. If the expected text changed, it aborts to force a script update. Otherwise it installs a trap to remove the temporary file, runs a `sed` range replacement into `$file.T`, verifies the temp file exists, and atomically replaces the original with `mv`.

## Dependencies
- POSIX shell runtime.
- README input format must still match the original libtool paragraph exactly.
- Writable target files.

## Integration points
- Intended to be run from release packaging, specifically `make dist`.
- Uses README content as a stable contract; packaging or documentation changes that alter that paragraph require updating this script too.

## Risks
- The match logic depends on exact paragraph boundaries and line count, so small README wording or formatting changes will hard-fail the release step.
- Temporary file handling uses `$file.T` without quoting in a few places, so paths containing shell metacharacters or whitespace are fragile.
- The trap removes only the temp file, not partial `mv` failures.

## Test/build signals
- Emits skip diagnostics for non-writable files and already-edited files.
- Non-zero exit means the README format drifted or file replacement failed, which would surface during `make dist` or release automation.
