# Research: sources/linux/arch/sparc/kernel/ttable_64.S

## Purpose
This file defines the SPARC V9 trap tables for TL0 and TL1, covering synchronous faults, interrupts, TSB misses, watchpoints, syscalls, user traps, kprobes/uprobes, and register-window spill/fill vectors.

## Important APIs/Data Structures
- Global tables: `sparc64_ttable_tl0` and `sparc64_ttable_tl1`.
- Named vectors include `tl0_iae`, `tl0_dae`, `tl0_iamiss`, `tl0_damiss`, `tl0_linux64`, `tl0_resv173` (uprobes), and TL1 companions like `tl1_damiss`, `tl1_irq*`, `tl1_paw`, and `tl1_vaw`.
- Macro families such as `TRAP`, `TRAP_NOSAVE`, `TRAP_IRQ`, `TRAPTL1`, `SPILL_*`, `FILL_*`, `SUN4V_*_MISS`, `LINUX_*_SYSCALL_TRAP`, and `TRAP_UTRAP` generate most entries.

## Control Flow
- Hardware indexes directly into TL0 or TL1 tables based on trap level.
- Access exceptions route to C handlers in `traps_64.c`.
- ITLB/DTLB miss slots include the miss-handler source files and thereby enter `tsb.S`.
- Many vectors at TL1 intentionally go straight to fatal handlers or minimal reporting logic because recovery options are limited above TL0.
- Window spill/fill vectors dispatch to the specialized overflow/underflow handlers and fixup variants.
- User trap, kprobe, kgdb, and uprobe vectors are placed in software-trap ranges rather than core hardware-fault ranges.

## Dependencies
- Depends on a large macro environment from SPARC64 entry headers plus included miss-handler snippets.
- Requires C handlers from `traps_64.c`, window handlers from `winfixup.S`/register-window files, and probe handlers from `uprobes.c`.

## Integration Points
- `traps_64.c` is the primary destination for most fault vectors.
- `tsb.S` services miss vectors.
- `utrap.S`, `uprobes.c`, and probe infrastructure use dedicated software-trap slots.
- Register-window handlers and fixup paths connect here via `SPILL_*` and `FILL_*` macros.

## Risks
- This file defines the architectural dispatch surface for the entire SPARC64 kernel; even small label or macro changes can break unrelated fault classes.
- TL1 entries are especially sensitive because they run with minimal context and often assume exact register state.
- Included miss-handler source means seemingly local edits can alter multiple trap slots.

## Test/Build Signals
- Link-time symbol resolution catches missing handler entrypoints quickly.
- Trap-slot names explicitly reveal feature gating such as `CONFIG_SMP`, `CONFIG_KGDB`, and uprobe/kprobe support.
- Correctness also depends on runtime patch sections used by sun4v and other CPU variants.

