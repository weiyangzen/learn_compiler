# Research: sources/gcc/libvtv/testsuite/other-tests/Makefile.am

## Purpose
This Automake fragment defines the hand-written `other-tests` harness. Unlike the DejaGNU-driven top-level testsuite, it creates staging directories and runs `scripts/run-testsuite.sh` directly.

## Important APIs/Data Structures
- Important targets are `stamp-subdir`, `check-script`, `check-am`, and `clean-local`.
- Key variables are `testing_script`, `libvtv_srcdir`, `libvtv_builddir`, and `CLEANFILES`.

## Control Flow
`stamp-subdir` creates `lib64` and `lib32`, then writes a timestamp file. `check-script` marks the shell runner executable and invokes it with source and build roots. `check-am` delegates directly to that custom target.

## Dependencies
It depends on Automake, the configured `libvtv_srcdir`/`libvtv_builddir`, and the shell runner script.

## Integration Points
This file is the sole entry point for the `other-tests` directory, so any path drift in `run-testsuite.sh` immediately surfaces here.

## Risks
- The custom harness bypasses DejaGNU, so it duplicates path and tool discovery logic that can drift separately from the main testsuite.
- It still creates `lib32` even though the shell script defaults `DATA_MODELS` to `64`, so some staging work may be unused on typical runs.

## Test/Build Signals
The signal is that `make check` in this directory creates the staging folders, runs the shell harness, and later cleans generated outputs and directories.
