# Research: sources/linux/arch/x86/include/asm/uprobes.h

## Purpose
Defines the x86 architecture-specific data structures and constants used by the generic uprobes subsystem to plant, emulate, and resume user-space probes.

## Important APIs/Data Structures
Key types are `uprobe_opcode_t`, `struct arch_uprobe`, and `struct arch_uprobe_task`. `struct arch_uprobe` stores original or XOL instruction bytes, XOL operation handlers, and per-instruction decode metadata for branches, default parameters, or push instructions. Constants include `MAX_UINSN_BYTES`, `UPROBE_XOL_SLOT_BYTES`, `UPROBE_SWBP_INSN`, and the optimization flags `ARCH_UPROBE_FLAG_CAN_OPTIMIZE` and `ARCH_UPROBE_FLAG_OPTIMIZE_FAIL`. The only exported helper here is `is_uprobe_at_func_entry()`.

## Control Flow
The generic uprobes core uses the constants and structs to decode an instruction, prepare execute-out-of-line state, and track per-task saved trap/single-step context in `arch_uprobe_task`. When unwinding or other consumers need to know whether the current stop is at a probed function entry, they call `is_uprobe_at_func_entry()`, which is real under `CONFIG_UPROBES` and a stub otherwise.

## Dependencies
The header includes `linux/notifier.h` and assumes x86 integer types such as `u8` and `s32` are already available through surrounding includes. Runtime behavior depends on the architecture-specific uprobes implementation and optional `CONFIG_X86_64` scratch-register handling.

## Integration Points
This is the architecture contract consumed by the generic uprobes subsystem and by user-unwind helpers in `asm/unwind_user.h`. It also informs any code that needs to interpret x86 breakpoint or execute-out-of-line state.

## Risks
The packed decode metadata in `struct arch_uprobe` is architecture-sensitive; a wrong instruction length, offset, or fixup classification would resume the probed task incorrectly. The per-task saved trap state also has to match the exact exception flow on both 32-bit and 64-bit x86.

## Test/Build Signals
`CONFIG_UPROBES` and `CONFIG_X86_64` are the key build signals. Runtime validation comes from planting software breakpoints, single-stepping probed instructions through XOL slots, and correctly identifying function-entry probes for unwinding and profiling.
