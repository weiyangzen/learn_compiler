# Research: sources/linux/arch/powerpc/math-emu/math_efp.c

## Purpose
Implements the SPE IEEE-754 compliance handler used on Freescale e500-class CPUs. It decodes trapped SPE instructions, emulates scalar and vector single/double SPE operations with soft-fp helpers, maintains SPEFSCR state, and optionally installs a rounding-mode handler at init time.

## Important APIs/Data Structures
Key APIs are `insn_type()`, `do_spe_mathemu()`, `speround_handler()`, and `spe_mathemu_init()`. Important data structures include `union dw_union` for paired GPR/EVR views, the large opcode constant table for EFS/EVFS/EFD instructions, and the `have_e500_cpu_a005_erratum` feature flag.

## Control Flow
`do_spe_mathemu()` fetches the trapped instruction from `regs->nip`, rejects non-SPE opcodes, classifies the instruction form, reads operand halves from `current->thread.evr[]` and GPRs, mirrors SPEFSCR into `__FPU_FPSCR`, and then executes one of several large switch trees for SPFP, DPFP, or vector forms. Results are written back to EVR/GPR state and exception bits are synchronized back to SPEFSCR; unsupported instructions fall into an illegal-instruction path.

## Dependencies
Depends on `soft-fp`, SPE register conventions, `pt_regs`, module/init infrastructure, and BookE/e500 architecture details from `asm/sfp-machine.h` and `asm/reg.h`.

## Integration Points
This file is the SPE-side analog of `math.c` and integrates with the PowerPC exception path for CPUs that expose SPE instead of a classic FPU. Its init hook also decides whether the rounding compatibility handler should be installed based on CPU quirks.

## Risks
The implementation is extremely branch-heavy and ISA-specific, so opcode coverage gaps or erratum handling mistakes can create silent numerical divergence. Because it splices together EVR and GPR halves manually, register-lane mixups are another realistic maintenance hazard.

## Test/Build Signals
Build signal is `obj-$(CONFIG_SPE) += math_efp.o` in the local Makefile. Runtime signal is the optional `spe_mathemu_init()` init hook; there is no dedicated self-test in the listed subset.
