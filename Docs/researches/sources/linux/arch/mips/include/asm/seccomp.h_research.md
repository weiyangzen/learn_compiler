# Research: sources/linux/arch/mips/include/asm/seccomp.h

## Purpose
This header provides the MIPS seccomp compatibility-mode syscall whitelist used by the generic seccomp layer when evaluating mode-1 compatibility behavior.

## Important APIs/Data Structures
The key API is `get_compat_mode1_syscalls()`, available under `CONFIG_COMPAT`. It returns a pointer to a negative-terminated array of syscall numbers for either O32 or N32 compatibility ABIs.

## Control Flow
Runtime selection occurs inside `get_compat_mode1_syscalls()`. If `CONFIG_MIPS32_O32` is enabled and the current thread carries `TIF_32BIT_REGS`, the O32 list is returned. Otherwise, if `CONFIG_MIPS32_N32` is enabled, the N32 list is returned. If neither case matches, the function calls `BUG()`, treating the state as impossible.

## Dependencies
The header depends on `linux/unistd.h` for syscall base numbers and on generic seccomp support via `asm-generic/seccomp.h`. It also relies on thread-flag infrastructure and `BUG()` being visible through that include chain.

## Integration Points
This file customizes the generic seccomp logic for MIPS compatibility ABIs. The generic layer can call the exported helper without having to understand the architecture’s multiple syscall-number spaces.

## Risks
The risk lies in ABI/config mismatches. If a thread reaches this code with an unsupported compatibility mode, the fallback is a kernel `BUG()`, so the surrounding assumptions must stay correct.

## Test/Build Signals
Build signals include correct exposure of the helper only when `CONFIG_COMPAT` is enabled. Runtime signals would be correct seccomp handling for O32 and N32 tasks, specifically that the returned syscall allowlist matches the active compatibility mode.
