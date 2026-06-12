# Research: sources/linux/tools/testing/selftests/x86/helpers.h

## Purpose
This header provides small shared helpers for x86 selftests: reading/writing EFLAGS and installing/removing signal handlers.

## Important APIs/Data Structures
It defines `get_eflags()`, `set_eflags()`, `sethandler()`, and `clearhandler()`. It includes `asm/processor-flags.h` and `kselftest.h`.

## Control Flow
The EFLAGS helpers use architecture-specific push/pop assembly. `sethandler()` fills a `struct sigaction`, installs a `SA_SIGINFO` handler plus caller flags, and exits via `ksft_exit_fail_msg()` on failure. `clearhandler()` restores default handling.

## Dependencies
It depends on signal APIs, x86 assembly syntax, and kselftest failure helpers.

## Integration Points
Many x86 selftests include this header for consistent signal setup and EFLAGS manipulation.

## Risks
Because `sethandler()` exits on failure, callers do not get a recoverable error path. EFLAGS writes can affect low-level test behavior and must be used carefully.

## Test/Build Signals
Compilation confirms architecture branches are valid. Runtime failures in signal setup are reported through kselftest failure messages.
