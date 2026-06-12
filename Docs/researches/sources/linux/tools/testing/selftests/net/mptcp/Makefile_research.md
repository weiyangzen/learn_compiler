# Research: sources/linux/tools/testing/selftests/net/mptcp/Makefile

## Purpose
This Makefile builds and installs MPTCP selftest programs, scripts, shared files, and includes. It defines which MPTCP tests run under kselftest and which helper binaries must be generated.

## Important APIs/Data Structures
- `CFLAGS` includes warnings, debug/optimization, UAPI headers, and `tools/include`.
- `TEST_PROGS` lists shell tests such as `diag.sh`, `mptcp_connect.sh`, join/sockopt/PM tests, and mode wrappers.
- `TEST_GEN_FILES` builds helper binaries including `mptcp_connect`, `mptcp_diag`, `mptcp_inq`, `mptcp_sockopt`, and `pm_nl_ctl`.
- `TEST_FILES` installs `mptcp_lib.sh` and settings.
- `TEST_INCLUDES` includes shared net shell helpers.

## Control Flow
The Makefile declares kselftest variables and includes `../../lib.mk`, which supplies generic build/install/run rules. No custom recipes are defined here.

## Dependencies
It depends on a C compiler, kernel UAPI headers, `tools/include`, and kselftest `lib.mk`.

## Integration Points
The listed shell wrappers call `mptcp_connect.sh`; `diag.sh` invokes generated binaries `mptcp_connect` and `mptcp_diag`. Shared `../lib.sh` and `../lib/sh/*.sh` are part of the include set.

## Risks
Relative include paths must match the kernel tree layout. Adding/removing generated helper sources requires keeping `TEST_GEN_FILES` in sync.

## Test/Build Signals
Successful build produces all helper binaries in `TEST_GEN_FILES`. Successful kselftest installation includes scripts, `mptcp_lib.sh`, settings, and shared includes.
