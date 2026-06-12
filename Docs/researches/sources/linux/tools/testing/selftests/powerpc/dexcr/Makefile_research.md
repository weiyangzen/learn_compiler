# Research: sources/linux/tools/testing/selftests/powerpc/dexcr/Makefile

## Purpose
Builds DEXCR selftests and small inspection/control helper tools.

## Important APIs/Data Structures
`TEST_GEN_PROGS` lists `dexcr_test` and `hashchk_test`; `TEST_GEN_FILES` lists `lsdexcr` and `chdexcr`; common sources are linked by generic rules with kernel-header includes.

## Control Flow
Make delegates to `lib.mk` and `flags.mk`, adding `$(KHDR_INCLUDES)` for prctl constants and related headers.

## Dependencies
Depends on DEXCR C sources, shared PowerPC flags, and kernel UAPI headers exposing `PR_PPC_*` controls.

## Integration Points
Integrated as the `dexcr` sub-suite under PowerPC selftests.

## Risks
New DEXCR aspects require coordinated updates across header, tools, tests, and kernel headers.

## Test/Build Signals
Build success emits two runnable tests and two helper files; runtime pass comes from `dexcr_test` and `hashchk_test` harness output.
