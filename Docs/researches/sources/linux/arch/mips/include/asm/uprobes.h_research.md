# Research: sources/linux/arch/mips/include/asm/uprobes.h

## Purpose
Defines the MIPS uprobe breakpoint encoding and per-uprobe arch state. It tells generic uprobes how large an instruction slot is, which software break codes to plant, and what task-local bookkeeping is needed for out-of-line execution.

## Important APIs/Data Structures
Key structs: `struct arch_uprobe`, `struct arch_uprobe_task`. Key typedefs: `uprobe_opcode_t`. Prominent macros/constants: `MAX_UINSN_BYTES`, `UPROBE_XOL_SLOT_BYTES`, `UPROBE_BRK_UPROBE`, `UPROBE_BRK_UPROBE_XOL`, `UPROBE_SWBP_INSN`, `UPROBE_SWBP_INSN_SIZE`.

## Control Flow
Mostly declarative. Runtime uprobes logic elsewhere relies on these constants and structures to decide how to place breakpoint instructions and track emulation state.

## Dependencies
Direct dependencies: `linux/notifier.h`, `linux/types.h`, `asm/break.h`, `asm/inst.h`. These includes show whether the header is binding to generic kernel helpers, other MIPS arch contracts, or exported uapi definitions.

## Integration Points
Used by generic uprobes and instruction-decoding code, with direct dependencies on MIPS break and instruction-format definitions.

## Risks
Probe correctness depends on matching the real trap encodings and instruction size. A mismatch breaks live instrumentation or causes unexpected SIGTRAP behavior.

## Test/Build Signals
The file is mostly declarative and is centered on exported types rather than callable code paths.
