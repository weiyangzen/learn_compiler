# Research: sources/linux/tools/testing/selftests/x86/amx.c

## Purpose
This 64-bit x86 selftest validates AMX tile xstate behavior, dynamic permission handling, signal-altstack sizing, fork inheritance, and generic xstate preservation for `XFEATURE_XTILEDATA`.

## Important APIs/Data Structures
Important structures and globals include `struct xstate_info xtiledata`, `struct xsave_buffer *stashed_xsave`, xfeature masks for tile config/data, and the `expected_result` enum. It uses `arch_prctl` commands `ARCH_GET_XCOMP_SUPP`, `ARCH_GET_XCOMP_PERM`, and `ARCH_REQ_XCOMP_PERM`, plus xstate helpers from `xstate.h`.

## Control Flow
`main()` checks AMX support, validates tile data xstate metadata, initializes a saved xstate buffer, installs a `SIGILL` handler, tests dynamic state without permission, requests tile data permission, tests fork behavior, runs generic xstate tests, and cleans up.

## Dependencies
The test requires x86_64, kernel AMX support, xstate helper implementation, `x86intrin.h`, signal handling, `arch_prctl`, and build linkage with `xstate.c`.

## Integration Points
The x86 Makefile builds it only as `amx_64` and adds `xstate.c` via `EXTRA_FILES`. It shares `helpers.h` signal-handler helpers and xstate common routines with AVX/APX tests.

## Risks
Behavior is hardware- and kernel-config-dependent. Incorrect altstack sizing or permission state can produce signals rather than ordinary assertion failures, and unsupported AMX returns `KSFT_SKIP`.

## Test/Build Signals
Runtime starts by checking `ARCH_GET_XCOMP_SUPP`; lack of tile support prints `no AMX support` and skips. Failures come from explicit `[FAIL]`/`err()` paths and generic xstate validation.
