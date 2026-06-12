# Research: sources/linux/arch/arm64/include/asm/futex.h

## Purpose
Implements arm64 futex atomic operations and compare-exchange helpers for user memory, with LL/SC and LSUI-based fast paths.

## Important APIs/Data Structures
- Functions and entry points: `__llsc_futex_cmpxchg`, `__lsui_cmpxchg64`, `__lsui_cmpxchg32`, `__lsui_futex_atomic_and`, `__lsui_futex_atomic_eor`, `__lsui_futex_cmpxchg`, `__futex_cmpxchg`, `arch_futex_atomic_op_inuser`, ....
- Important macros/constants: `__ASM_FUTEX_H`, `FUTEX_MAX_LOOPS`, `LLSC_FUTEX_ATOMIC_OP`, `LSUI_FUTEX_ATOMIC_OP`, `FUTEX_ATOMIC_OP`.

## Control Flow
The LL/SC path loops up to `FUTEX_MAX_LOOPS` with privileged uaccess enabled, using exception-table fixups to translate faults. When `CONFIG_ARM64_LSUI` is enabled, the header exposes alternative user-memory atomics that rely on LSUI instructions and TTBR0 enable/disable wrappers. The public helpers then choose the appropriate primitive.

## Dependencies
- Direct header dependencies: `<linux/futex.h>`, `<linux/uaccess.h>`, `<asm/errno.h>`, `<asm/lsui.h>`.
- Configuration gates visible in this file: `CONFIG_ARM64_LSUI`.

## Integration Points
This is the architecture backend for futex wake/wait atomic modifications on user addresses.

## Risks
User-memory atomics combine access permissions, fault recovery, and ordering. Bugs here can deadlock userspace synchronization or turn page faults into silent data corruption.

## Test/Build Signals
This is a header-only contract, so the main build signal is successful inclusion and use by arm64 translation units rather than a standalone test target. Configuration gating is visible through `CONFIG_ARM64_LSUI`, so meaningful coverage depends on building the relevant arm64 configurations.
