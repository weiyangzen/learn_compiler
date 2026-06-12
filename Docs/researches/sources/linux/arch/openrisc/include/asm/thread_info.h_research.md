# Research: sources/linux/arch/openrisc/include/asm/thread_info.h

## Purpose
Defines the per-thread low-level state layout, thread flags, and current-thread lookup helpers that the OpenRISC entry path and scheduler rely on.

## Important APIs/Data Structures
- declarations: `asm`
- data structures/types: `struct should`, `struct shares`, `struct thread_info`, `struct task_struct`, `struct from`
- macros/constants: `_ASM_THREAD_INFO_H`, `THREAD_SIZE_ORDER`, `THREAD_SIZE`, `INIT_THREAD_INFO`, `current_thread_info`, `get_thread_info`, `put_thread_info`, `TIF_SYSCALL_TRACE`, `TIF_NOTIFY_RESUME`, `TIF_SIGPENDING`

## Control Flow
The file has no runtime control flow of its own; its effect comes from the constants, type layouts, or declarations that downstream code consumes.

## Dependencies
- Direct includes: `asm/types.h`, `asm/processor.h`

## Integration Points
- Exposes declarations such as `asm` to other OpenRISC translation units.
- Included from OpenRISC C or assembly sources that need exact constants, layouts, or helper signatures.

## Risks
Headers like this are easy to treat as inert, but small constant or inline-helper changes can silently desynchronize assembly, C, and userspace assumptions.

## Test/Build Signals
Build confidence mostly comes from inclusion by the architecture sources that consume these declarations and from successful compilation of those users.
