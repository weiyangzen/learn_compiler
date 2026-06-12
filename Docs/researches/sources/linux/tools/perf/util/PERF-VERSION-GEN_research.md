# Research: sources/linux/tools/perf/util/PERF-VERSION-GEN

## Purpose

Shell script that generates `PERF-VERSION-FILE` containing the current perf version string.

## Important APIs/Data Structures

Inputs are an optional output directory argument, kernel Makefile version, git commit ID, and existing `PERF-VERSION-FILE`. Output is `#define PERF_VERSION "<version>"` written to `${OUTPUT}PERF-VERSION-FILE`.

## Control Flow

The script chooses `GVF`, gets `TAG` from the kernel Makefile when in a git tree, appends abbreviated git commit ID, falls back to an existing top-level version file when outside git, normalizes separators/trailing `.0`, strips leading `v`, compares with the existing generated file, and rewrites only on change.

## Dependencies

Depends on `/bin/sh`, `make -C ../.. kernelversion`, `git log`, `cut`, `sed`, `expr`, and relative layout under the Linux/perf tree.

## Integration Points

Used by perf build rules to keep compiled version metadata current while avoiding unnecessary rewrites.

## Risks

Relative paths assume invocation from `tools/perf/util` or equivalent build context. Missing git/make metadata can produce an empty or fallback version. Rewriting is not atomic.

## Test/Build Signals

Run during perf build and verify `PERF-VERSION-FILE` updates when kernel version or commit changes and remains unchanged when the version is identical.
