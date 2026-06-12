# Research: sources/linux/tools/perf/check-headers.sh

## Purpose

`check-headers.sh` checks that perf's copied kernel headers, syscall tables, generated-beauty inputs, and selected library files stay synchronized with the kernel tree. It reports warnings for drift rather than failing hard in normal completion.

## Important APIs/Data Structures

- `FILES[]` lists ordinary `tools/<path>` copies compared with kernel `<path>` originals.
- `SYNC_CHECK_FILES[]` lists files compared while ignoring `__ignore_sync_check__` annotations.
- `BEAUTY_FILES[]` lists kernel headers copied under `tools/perf/trace/beauty/`.
- `FAILURES[]` accumulates mismatched file pairs.
- Helper functions:
  - `check_2 tools_file orig_file [diff args]`
  - `check file [diff args]`
  - `beauty_check file [diff args]`
  - `check_ignore_some_hunks orig_file`

## Control Flow

The script first checks for `../../include`; if the kernel include tree is missing, it prints a warning and exits successfully, which supports detached perf tarballs. Otherwise it moves to the kernel root, compares all simple files, compares sync-check files with an ignore regex, runs several custom `diff` comparisons with extra ignore patterns, checks non-symmetric syscall table locations, checks beauty inputs, checks duplicated hashmap library files, and finally checks `lib/list_sort.c` while filtering known ignored hunks. It returns to `tools/perf` and prints a warning block with suggested `diff -u` commands if any failures were recorded.

## Dependencies

- Requires bash arrays and functions.
- Uses `diff`, `grep`, `wc`, `eval`, `cd`, and shell pattern/array expansion.
- Assumes it is run from `tools/perf`, where `../..` reaches the kernel root and `tools/...` paths exist.
- Consumes ignore-hunk files under `tools/perf/check-header_ignore_hunks/`.

## Integration Points

- Used by perf maintainers/build checks to identify copied-header drift.
- Coordinates with `tools/perf/trace/beauty/` generators that rely on copied UAPI/header files.
- Connects perf-local copies under `tools/` with canonical kernel files under `include/`, `arch/`, `scripts/`, `lib/`, and `tools/lib/bpf`.

## Risks

- `cmd="diff ..."` followed by `eval "$cmd"` is sensitive to quoting and paths; the current file lists are controlled constants, but new entries with unusual characters would be risky.
- Missing originals are ignored by `check_2()` because comparisons only run when `orig_file` exists.
- `grep -vf` ignore-hunk matching can accidentally suppress unrelated changes if patterns are too broad.
- This script warns instead of failing when differences exist, so automation must parse output if drift should block a build.

## Test/Build Signals

- Running from a full kernel checkout should print no warning when copied files match expected content.
- Running from a detached tree without `../../include` prints `Skipped check-headers due to missing ../../include` and exits 0.
- Drift is reported as `Warning: Kernel ABI header differences:` followed by `diff -u` commands.
