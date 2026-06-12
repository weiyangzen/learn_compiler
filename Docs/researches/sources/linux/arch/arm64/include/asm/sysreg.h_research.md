# Research: sources/linux/arch/arm64/include/asm/sysreg.h

## Purpose
This is the master arm64 system-register definition header. It encodes register numbers, instruction constructors, bitfields, access macros, and large tables of architectural register/opcode constants used throughout the arm64 kernel.

## Important APIs/data structures
The foundational APIs are `sys_reg()`, `sys_insn`, field extractors like `sys_reg_Op0()`, emit helpers such as `__emit_inst()`, PSTATE encoders (`SET_PSTATE_*`), raw accessors `read_sysreg()`, `write_sysreg()`, `read_sysreg_s()`, `write_sysreg_s()`, and modifier helpers `sysreg_clear_set()`, `sysreg_clear_set_s()`, and `write_sysreg_hcr()`. The file then exports a very large inventory of `SYS_*` register encodings, TLBI opcodes, instruction constants, SCTLR/MAIR/MTE/PIE/POE/GCS/GIC field definitions, and convenience field-prep/get macros.

## Control flow
Most of the file is declarative, but some helpers have runtime logic. `write_sysreg_s()` special-cases constant zero so LLVM emits `xzr`. `sysreg_clear_set*()` read-modify-write only when the new value differs. `write_sysreg_hcr()` conditionally emits an erratum-safe `dsb nsh; msr hcr_el2; isb` sequence when the Ampere workaround applies. `read_sysreg_par()` wraps PAR_EL1 access in optional `dmb sy` barriers selected by the alternative mechanism for erratum 1508412.

## Dependencies
It depends on `linux/bits.h`, `linux/stringify.h`, `linux/kasan-tags.h`, `linux/kconfig.h`, `asm/gpr-num.h`, and `asm/alternative.h`, plus the generated `asm/sysreg-defs.h`. Many later headers rely on the constants defined here.

## Integration points
This header is used everywhere: MM/page-table code, pointer auth, TLB flushes, trap decoding, GIC, PMU/AMU, virtualization, MTE, protection overlays, KVM, and CPU feature probing all consume its definitions. `asm/pgtable-prot.h`, `asm/pointer_auth.h`, `asm/por.h`, `asm/tlbflush.h`, `asm/topology.h`, and many others directly depend on it.

## Risks
It is enormous and central. Encoding mistakes can silently program the wrong register or instruction. Because it mixes raw architectural constants with Linux-specific field aliases and erratum-aware helper macros, maintenance errors can affect many unrelated subsystems at once. The assembler/C dual definitions (`mrs_s`, `msr_s`, `__emit_inst`) are another area where divergence would be expensive.

## Test/build signals
Signals are broad: successful assembly and C compilation against the access macros, correct alternative patching, valid system-register reads/writes across subsystems, and erratum-specific behavior on affected CPUs. The file contains some self-protecting helper structure, such as forced type checks on `read_sysreg_s()` / `write_sysreg_s()`, but most validation is integration-level rather than local.
