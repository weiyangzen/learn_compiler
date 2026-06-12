# Research: sources/linux/tools/testing/selftests/arm64/fp/vlset.c

## Purpose
Command wrapper that sets SVE or SME vector length for the next executed program, similar to an environment launcher for vector-length-sensitive tests.

## Important APIs/Data Structures
Global options track `inherit`, `no_inherit`, `force`, requested `vl`, and selected prctl operations (`PR_SVE_SET_VL`/`GET_VL` by default, SME alternatives with `--sme`). `options[]` defines `--force`, `--inherit`, `--no-inherit`, `--max`, `--sme`, and `--help`.

## Control Flow
`parse_options()` validates flags, parses a vector length or `--max`, and requires a command. `main()` checks requested VL bits, optionally checks SVE HWCAP, calls prctl with `PR_SVE_SET_VL_ONEXEC` and optional inherit, verifies with GET, then `execvp()`s the requested command. Errors map to shell-like exit codes 2, 126, or 127.

## Dependencies
Depends on `getopt_long`, auxv HWCAP probing, `prctl()`, and `asm/sigcontext.h` VL masks. SME mode reuses SVE-named flag constants where the UAPI shares layout.

## Integration Points
Useful for running sibling tests under a specific SVE/SME vector length without embedding VL setup in each executable.

## Risks
The feature check only tests `HWCAP_SVE`; when `--sme` is selected, SME-specific availability is not checked here. `--force` can intentionally run unsupported paths for debugging. The parsed `--no-inherit` flag is accepted but only affects conflict validation because on-exec setup is always used.

## Test/Build Signals
Build is a normal C binary. Runtime success is observed by the launched command executing with the requested vector length; wrapper errors print to stderr with shell-compatible status.
