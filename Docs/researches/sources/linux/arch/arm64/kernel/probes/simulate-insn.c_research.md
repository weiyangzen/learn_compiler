# Research: sources/linux/arch/arm64/kernel/probes/simulate-insn.c

## Purpose
- Emulates selected AArch64 instructions that cannot safely execute from an out-of-line probe slot.
- Covers branch, return, PC-relative address generation, and literal load patterns used by both kprobes and uprobes.

## Important APIs/Data Structures
- Register helpers: `set_x_reg()`, `set_w_reg()`, `get_x_reg()`, `get_w_reg()`.
- `update_lr()`: updates LR and, for user mode with GCS enabled, mirrors the call on the guarded control stack.
- Simulation entry points such as `simulate_b_bl()`, `simulate_ret()`, `simulate_cbz_cbnz()`, `simulate_ldr_literal()`, and `simulate_nop()`.

## Control Flow
- Each simulator decodes the needed fields from the opcode, inspects register state in `pt_regs`, and writes back new registers or PC.
- Conditional branches use dedicated predicate helpers (`check_cbz`, `check_cbnz`, `check_tbz`, `check_tbnz`).
- Call and return simulators integrate with user-mode GCS: they push or validate/pull return addresses and force `SIGSEGV` on mismatch or access failure.

## Dependencies
- Depends on `pt_regs` helpers, trap helpers, and `asm/gcs.h` guarded control stack primitives.
- Invoked through function pointers assigned by `decode-insn.c`.

## Integration Points
- Shared by kprobes and uprobes via the decoder API.
- Preserves architectural side effects that matter for probe transparency, especially LR/PC updates and user-mode GCS behavior.

## Risks
- Simulation bugs are correctness bugs in probed execution, not just observability bugs.
- GCS integration makes return and call simulation security-sensitive for userspace probing.
- Only a subset of instruction forms are supported; unsupported forms must stay rejected by the decoder.

## Test/Build Signals
- Built for both `CONFIG_KPROBES` and `CONFIG_UPROBES`.
- Validation is runtime: successful probing of simulated instructions without control-flow corruption is the main signal.

