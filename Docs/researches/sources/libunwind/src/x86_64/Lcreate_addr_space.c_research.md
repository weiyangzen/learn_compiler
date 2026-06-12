# Research: sources/libunwind/src/x86_64/Lcreate_addr_space.c

## Purpose
This translation unit builds the x86_64 local-only variant of `Gcreate_addr_space.c` by defining `UNW_LOCAL_ONLY` and including the shared implementation source.

## Important APIs/Data Structures
The file itself declares no new structs or functions. It relies on preprocessor selection to instantiate whatever API surface `Gcreate_addr_space.c` provides under local-only visibility rules.

## Control Flow
Compilation is the only real control flow here: `UNW_LOCAL_ONLY` is set first, then the generic/backend source is textually included. For `Lglobal.c` and similar wrappers, additional preprocessor guards prevent the include when a remote-only build is requested.

## Dependencies
Depends on `<libunwind.h>` plus `Gcreate_addr_space.c`. The included implementation file is outside the assigned subset, so this report is limited to what this wrapper itself makes explicit.

## Integration Points
This file is the build-system hook that turns the shared implementation into the local-only library object used by `L*` tests in `sources/libunwind/tests`. The resulting object is part of the `$(LIBUNWIND_local)` link path referenced throughout `tests/Makefile.am`.

## Risks
Because the wrapper contributes behavior only through preprocessor state, drift between the included source and local-only compile assumptions can be easy to miss. Debugging also tends to land in the included file rather than this wrapper.

## Test/Build Signals
There is no standalone test target for `Lcreate_addr_space`. Coverage is indirect through local-only executables such as `Ltest-bt`, `Ltest-trace`, `Ltest-resume-sig`, `Lperf-trace`, and related targets named in `sources/libunwind/tests/Makefile.am`.
