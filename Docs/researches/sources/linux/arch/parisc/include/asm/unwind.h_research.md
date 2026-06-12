# Research: sources/linux/arch/parisc/include/asm/unwind.h

## Purpose
Defines the PA-RISC unwind table metadata and public unwinder interfaces used for stack tracing and blocked-task backtraces.

## Important APIs/Data Structures
Notable data structures include `unwind_table_entry`, `unwind_table`, `unwind_frame_info`, `unwind_table`. Key callable interfaces are `unwind_table_add`, `unwind_table_remove`, `unwind_frame_init`, `unwind_frame_init_from_blocked_task`, `unwind_frame_init_task`, `unwind_once`, `unwind_to_user`, `unwind_init`. Important macros/constants include `_UNWIND_H_`, `MAX_UNWIND_ENTRIES`.

## Control Flow
There is no executable logic in this header, but the declared flow is explicit: unwind tables are registered with `unwind_table_add()`, frame state is initialized from a task or `pt_regs`, and callers advance one frame at a time with `unwind_once()` or continue until user mode with `unwind_to_user()`.

## Dependencies
Direct dependencies visible in the file include `linux/list.h`. Those headers provide the register layouts, generic helpers, ABI types, or framework hooks that this file layers PA-RISC behavior on top of.

## Integration Points
The header integrates with other PA-RISC architecture code, especially low-level entry, MM, scheduling, and platform support files that include it to share constants or inline helpers.

## Risks
The data structures mirror PA-RISC ABI unwind records closely. Field-layout mistakes or stale interpretation of save bits would produce misleading backtraces that can hide the real failure point during kernel debugging.

## Test/Build Signals
The main build signal is successful inclusion by PA-RISC code and, where inline assembly is involved, successful assembly under the relevant 32-bit or 64-bit configuration. Runtime confidence comes from the subsystems that rely on these declarations.
