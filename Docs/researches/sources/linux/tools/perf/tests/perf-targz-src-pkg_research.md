# Research: sources/linux/tools/perf/tests/perf-targz-src-pkg

## Purpose
Shell test for the kernel make target that packages perf sources into a tarball suitable for building outside the full kernel tree.

## Important APIs/Data Structures
The script interface is a single argument, `PERF`, pointing at a perf path. It invokes `make perf-targz-src-pkg`, `tar xf`, and `make -C <extracted>/tools/perf`.

## Control Flow
It changes from the perf path to the kernel tools root, builds the `perf-*.tar.gz` package, extracts the newest tarball into a temporary directory, deletes the tarball, builds perf inside the extracted tree, captures the build status, removes the temp tree, and exits with that status.

## Dependencies
Depends on GNU make, tar, mktemp, shell `set -e`, and a complete `tools/perf/MANIFEST`. It assumes the packaging target names the tarball `perf-*.tar.gz`.

## Integration Points
This is a perf shell test that guards source packaging after files move between `tools/perf`, `tools/include`, and related tool directories.

## Risks
The `ls -rt perf-*.tar.gz` selection can be confused by stale tarballs if cleanup fails. It does a real build, so toolchain or missing dependency issues surface as failures.

## Test/Build Signals
Exit code is the extracted perf build return code. A packaging omission usually appears as a build failure inside the temporary source tree.
