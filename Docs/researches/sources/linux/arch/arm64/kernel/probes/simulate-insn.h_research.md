# Research: sources/linux/arch/arm64/kernel/probes/simulate-insn.h

## Purpose
- Declares the arm64 probe instruction simulators shared by kprobes and uprobes.
- Keeps the decoder-to-simulator callback surface explicit and narrow.

## Important APIs/Data Structures
- Prototypes for all simulation handlers: `simulate_adr_adrp`, `simulate_b_bl`, `simulate_b_cond`, `simulate_br_blr`, `simulate_ret`, `simulate_cbz_cbnz`, `simulate_tbz_tbnz`, `simulate_ldr_literal`, `simulate_ldrsw_literal`, and `simulate_nop`.

## Control Flow
- No runtime control flow in the header itself.
- Callers store these functions in `arch_probe_insn.handler` and dispatch them from probe exception paths.

## Dependencies
- Relies on `u32` and `struct pt_regs` definitions provided by includers through existing kernel headers.

## Integration Points
- Included by `decode-insn.c` so instruction classification can bind handlers.
- Implementations live in `simulate-insn.c`; users are `kprobes.c` and `uprobes.c`.

## Risks
- Any signature drift would break shared probe infrastructure at compile time.
- Missing declarations would hide cross-file coupling between decode and execution paths.

## Test/Build Signals
- Compile-time integration is the main signal.
- Runtime coverage comes from all simulated probe instruction classes.

