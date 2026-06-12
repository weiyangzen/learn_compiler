# Research: sources/linux/arch/arm64/include/asm/uprobes.h

## Purpose
- Defines ARM64-specific uprobes breakpoint encoding, instruction slot sizing, and per-probe state structures.

## Important APIs/data structures
- `UPROBE_SWBP_INSN`, `UPROBE_SWBP_INSN_SIZE`, and `UPROBE_XOL_SLOT_BYTES` describe the BRK-based software breakpoint format and execute-out-of-line slot size.
- `uprobe_opcode_t`, `struct arch_uprobe`, and `struct arch_uprobe_task` provide the architecture payload stored by generic uprobes code.
- `uprobe_brk_handler()` and `uprobe_single_step_handler()` are the arch callbacks used when exceptions hit uprobes instrumentation.

## Control flow
- Generic uprobes plants `UPROBE_SWBP_INSN`; on trap, ARM64 exception handling routes to `uprobe_brk_handler()` and optionally to a single-step handler when execute-out-of-line or simulation is needed.

## Dependencies
- Depends on debug monitor support, instruction decoding, and generic probe instruction helpers from `asm/debug-monitors.h`, `asm/insn.h`, and `asm/probes.h`.

## Integration points
- Bridges generic uprobes infrastructure with ARM64 BRK exceptions and instruction emulation state.

## Risks
- Breakpoint size or opcode mismatches would desynchronize instruction replacement and corrupt probed user code.
- The empty `arch_uprobe_task` means task-local state is intentionally minimal, so any future need for per-task bookkeeping must preserve existing assumptions.

## Test/build signals
- Build behavior changes with `CONFIG_UPROBES`; without it the single-step handler compiles to a stub returning `DBG_HOOK_ERROR`.
