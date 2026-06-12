# Research: sources/linux/arch/arm64/kvm/hyp/aarch32.c

## Purpose
This file provides the small AArch32 emulation helpers that hyp code needs for trapped 32-bit guests: condition-code validation and program-counter/ITSTATE advancement after emulated instructions.

## Important APIs/Data Structures
- `cc_map[16]` is the compact condition-code truth table indexed by NZCV state.
- Public helpers are `kvm_condition_valid32()` and `kvm_skip_instr32()`.
- `kvm_adjust_itstate()` is the internal helper for Thumb IT block progression.

## Control Flow
- `kvm_condition_valid32()` first filters trap classes that can originate from conditional AArch32 instructions.
- It decodes either the explicit condition field or Thumb ITSTATE-derived condition, then checks it against the CPSR NZCV bits via `cc_map`.
- `kvm_skip_instr32()` advances PC by 2 or 4 bytes depending on Thumb and trapped instruction length, then updates ITSTATE if needed.

## Dependencies
- Uses AArch32/AArch64 CPSR and ESR helpers from `asm/kvm_emulate.h` and `asm/kvm_hyp.h`.
- Depends on the vCPU register accessor macros such as `vcpu_cpsr()` and `vcpu_pc()`.

## Integration Points
- `handle_exit.c` uses the generic `kvm_condition_valid()` path, which routes AArch32 guests through this implementation.
- `hyp/include/hyp/adjust_pc.h` calls `kvm_skip_instr32()` when skipping emulated 32-bit instructions.

## Risks
- ITSTATE handling is delicate; a wrong shift or mask will desynchronize Thumb control flow after emulated instructions.
- The function intentionally handles only trap classes that can be conditional; future EC additions must preserve that filter.

## Test/Build Signals
- There are no explicit assertions here, so regressions show up as incorrect AArch32 guest execution.
- Build confidence comes from narrow scope and reuse of architected constants, but functional validation needs 32-bit guest trap tests.
