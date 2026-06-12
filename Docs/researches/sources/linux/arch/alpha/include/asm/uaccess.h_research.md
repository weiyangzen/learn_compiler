# Research: sources/linux/arch/alpha/include/asm/uaccess.h

## Purpose
Implements Alpha user-memory access primitives, fault-table annotations, and copy/clear helpers for safe kernel<->user transfers.

## Important APIs/Data Structures
- Key callable entry points: `raw_copy_from_user, raw_copy_to_user, clear_user`.
- Important data structures: `__large_struct`.
- Important macros/constants: `__ALPHA_UACCESS_H, put_user, get_user, __put_user, __get_user, EXC, __get_user_nocheck, __get_user_check`.

## Control Flow
- Mostly header-driven control flow: callers enter through inline helpers such as `raw_copy_from_user, raw_copy_to_user, clear_user` and the logic expands at compile time.
- Macro definitions such as `__ALPHA_UACCESS_H, put_user, get_user, __put_user` steer compile-time selection, calling conventions, or ABI-visible constants.
- Contains switch-based decoding logic, so runtime behavior depends on syscall number, access width, or error-class inputs.
- Fault-handling flow is coupled to exception-table fixups, allowing user-memory operations to recover from access faults.

## Dependencies
- Includes `asm-generic/access_ok.h`.
- Includes `asm/extable.h`.

## Integration Points
- Integrated through Alpha kernel code that includes this header, plus generic subsystems expecting arch hooks or constants.

## Risks
- Heavy inline assembly or PALcode coupling makes behavior sensitive to compiler constraints, calling conventions, and emulator/firmware differences.
- Fault recovery relies on precise exception-table metadata; small instruction-sequence changes can silently break user-copy safety.

## Test/Build Signals
- Primary build signal is successful inclusion/compilation in an Alpha kernel configuration; there are no file-local unit tests in the listed source set.
