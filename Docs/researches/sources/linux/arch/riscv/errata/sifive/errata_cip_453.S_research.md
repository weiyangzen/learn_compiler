# Research: sources/linux/arch/riscv/errata/sifive/errata_cip_453.S

## Purpose
This assembly file implements the SiFive CIP-453 trap workaround by sign-extending `badaddr` before dispatching to the normal fault handlers.

## Important APIs/data structures
The macro `ADD_SIGN_EXT` loads `PT_BADADDR` from the saved register frame, checks bit 38, sign-extends into the upper bits when needed, and stores the fixed value back. It exports two trap entry points: `sifive_cip_453_page_fault_trp` and `sifive_cip_453_insn_fault_trp`.

## Control flow
Each trap helper first applies `ADD_SIGN_EXT` to the saved context, then jumps directly to the normal handler: `do_page_fault` or `do_trap_unknown` for page faults depending on `CONFIG_MMU`, and `do_trap_insn_fault` for instruction faults.

## Dependencies
It depends on trap-frame offsets from `asm-offsets.h`, the alternative/errata infrastructure that redirects to these handlers, and the core trap handlers it tail-jumps into.

## Integration points
The SiFive errata dispatcher enables this workaround for affected cores, and trap-vector patching or alternative entries route execution through these helper symbols.

## Risks
Trap-path assembly is unforgiving. A wrong offset or sign-extension mask would corrupt saved exception state and mis-handle real page faults. Because it jumps into shared handlers, the register/frame contract must remain exact.

## Test/build signals
Signals include successful assembly and link resolution, plus runtime verification that instruction/data fault addresses on affected SiFive systems are properly sign-extended.
