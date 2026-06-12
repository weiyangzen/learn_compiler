# Research: sources/linux/arch/sparc/kernel/etrap_64.S

## Purpose
Implements SPARC64 trap-entry preparation for normal traps, IRQ traps, syscalls, and TL>1 captures. It saves trap state, resolves register-window spill cases, switches MMU/context state when needed, and lands on a fully formed kernel `pt_regs` frame.

## Important APIs/Data Structures
- Entry symbols are `etrap`, `etrap_irq`, `etrap_syscall`, and `etraptl1`.
- Uses thread-info offsets like `TI_FLAGS`, `TI_FPDEPTH`, `TI_FPSAVED`, and per-CPU/per-thread register conventions around `%g6`.
- Uses patchable instructions for sun4v and M7 features, including alternate global selection and ADI-related `TSTATE_MCDE` behavior.

## Control Flow
- Load thread register, read trap state (`%tstate/%tpc/%tnpc/%tt`), and materialize a `pt_regs` frame on the trap stack.
- If there are no saveable windows, branch into user or kernel spill handling; otherwise `save` into the trap frame.
- For spill paths, switch context and state as needed, store globals/ins, update `%tstate/%tnpc`, reload per-CPU base, and `done` into the common handler continuation.
- `etraptl1` walks lower trap levels, saving `tstate/tpc/tnpc/tt` snapshots before reentering the main trap-save flow.

## Dependencies
- Depends on SPARC64 privileged register semantics, trap-table setup, thread-info offsets, and patch sections consumed elsewhere during boot/runtime patching.
- Integrates with `entry.h` trap consumers and with sun4v/M7 patch machinery.

## Integration Points
- Front door for SPARC64 exceptions, syscalls, and interrupts before C handlers.
- Preserves enough metadata for later debug/error handling and nested-trap diagnosis.

## Risks
- Context switching and window spill handling are extremely stateful; mistakes corrupt trap stacks or user FP state.
- The file embeds CPU-feature-specific patch sites, so changes must preserve patch section assumptions.

## Test/Build Signals
- Build signal is correct assembly and patch section generation.
- Runtime signals are successful syscall/interrupt entry, correct nested-trap recovery, and absence of stack corruption under heavy trap load.
