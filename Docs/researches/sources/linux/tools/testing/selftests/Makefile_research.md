# Research: sources/linux/tools/testing/selftests/Makefile

## Purpose
Top-level kselftest dispatcher for building, running, installing, packaging, and cleaning all configured selftest target directories.

## Important APIs/Data Structures
Defines sorted `TARGETS`, hotplug targets, skip handling via `SKIP_TARGETS`, `FORCE_TARGETS`, output/include variables, `KHDR_INCLUDES`, install paths, `TEST_LIST`, and targets such as `all`, `run_tests`, `install`, `gen_tar`, and `clean`.

## Control Flow
For each target directory it creates an output subdirectory and recursively invokes make with `OUTPUT`, `O`, and install/test variables. Install also copies kselftest runner scripts, emits a test list, records a git version when available, and can create a tarball.

## Dependencies
Depends on kernel build variables, `scripts/subarch.include`, per-subdirectory Makefiles, generated UAPI headers, and kselftest library conventions.

## Integration Points
This is the root integration point for every selftest subtree, including the acct, ALSA, amd-pstate, and arm64 subtrees in this work item.

## Risks
Recursive build behavior can mask failures unless `FORCE_TARGETS=1`. Target list ordering and skip filtering influence what gets built and installed. Out-of-tree output path handling is sensitive to `O` and `KBUILD_OUTPUT`.

## Test/Build Signals
`make all`, `make run_tests`, `make install`, `make gen_tar`, and `make clean` are the main signals. A successful default build requires at least one target unless forced.
