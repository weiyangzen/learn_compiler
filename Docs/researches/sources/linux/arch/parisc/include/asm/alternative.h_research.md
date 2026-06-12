# Research: sources/linux/arch/parisc/include/asm/alternative.h

## Purpose
Architecture header that defines PARISC architecture-specific constants, declarations, inline helpers, and ABI-visible layouts.

## Important APIs/Data Structures
Named structures: `struct alt_instr`. Primary exported declarations: `set_kernel_text_rw`, `apply_alternatives_all`. Important macros/constants: `ALT_COND_ALWAYS`, `ALT_COND_NO_SMP`, `ALT_COND_NO_DCACHE`, `ALT_COND_NO_ICACHE`, `ALT_COND_NO_SPLIT_TLB`, `ALT_COND_NO_IOC_FDC`, `ALT_COND_RUN_ON_QEMU`, `INSN_PxTLB`, `INSN_NOP`, `ALTERNATIVE`.

## Control Flow
Most logic is compile-time: macros, inline helpers, and declarations are selected by preprocessor guards and then inlined into callers. The visible feature split is controlled by `__ASSEMBLER__`.

## Dependencies
Direct include dependencies: `linux/init.h`, `linux/types.h`, `linux/stddef.h`, `linux/stringify.h`. Behavior/layout depends on config guards such as `__ASSEMBLER__`.

## Integration Points
Integrated by inclusion from PARISC platform code and generic kernel subsystems that need architecture-specific types, constants, or inline helpers.

## Risks
Because this is a shared architecture header, small macro or layout changes have wide blast radius across callers. Structure and typedef definitions are ABI- or layout-sensitive for any assembly, firmware, or userspace-facing code that consumes them. Configuration splits under `__ASSEMBLER__` need coverage because one variant can rot while another remains buildable.

## Test/Build Signals
Signals are mostly indirect: successful inclusion in full-kernel builds and behavior of the subsystems that consume the declarations here.
