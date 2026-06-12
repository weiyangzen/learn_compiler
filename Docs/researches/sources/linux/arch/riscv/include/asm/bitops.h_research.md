# Research: sources/linux/arch/riscv/include/asm/bitops.h

## Purpose
This header provides atomic operations and ordering primitives for the RISC-V Linux port, with its visible interface centered on `variable__ffs`, `variable__fls`, `variable_ffs`, `variable_fls`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Key callable symbols or inline helpers: `variable__ffs`, `variable__fls`, `variable_ffs`, `variable_fls`, `arch_test_and_set_bit`, `arch_test_and_clear_bit`, `arch_test_and_change_bit`, `arch_set_bit`, `arch_clear_bit`, `arch_change_bit`.
- Notable macros/constants: `_ASM_RISCV_BITOPS_H`, `__HAVE_ARCH___FFS`, `__HAVE_ARCH___FLS`, `__HAVE_ARCH_FFS`, `__HAVE_ARCH_FLS`, `CTZW`, `CLZW`, `__ffs`, `__fls`, `ffs`, `fls`, `__AMO`.

## Control Flow
This file exposes behavior through helpers such as `variable__ffs`, `variable__fls`, `variable_ffs`, `variable_fls`, `arch_test_and_set_bit`, `arch_test_and_clear_bit`, which surrounding architecture or subsystem code calls in context. The main control split is compile-time selection through ifndef  _ASM_RISCV_BITOPS_H, ifndef  _LINUX_BITOPS_H, if  !(defined(CONFIG_RISCV_ISA_ZBB) && defined(CONFIG_TOOLCHAIN_HAS_ZBB)) || defined(NO_ALTERNATIVE), if  (BITS_PER_LONG == 64), elif  (BITS_PER_LONG == 32), if  (BITS_PER_LONG == 64).

## Dependencies
- Direct includes: `linux/compiler.h`, `asm/barrier.h`, `asm/bitsperlong.h`, `asm-generic/bitops/__ffs.h`, `asm-generic/bitops/__fls.h`, `asm-generic/bitops/ffs.h`, `asm-generic/bitops/fls.h`, `asm/alternative-macros.h`, `asm/hwcap.h`, `asm-generic/bitops/ffz.h`.
- Important build-time gates: `CONFIG_RISCV_ISA_ZBB`, `CONFIG_TOOLCHAIN_HAS_ZBB`.

## Integration Points
Integration happens through callers of `variable__ffs`, `variable__fls`, `variable_ffs`, `variable_fls`, `arch_test_and_set_bit`; neighbor headers such as `linux/compiler.h`, `asm/barrier.h`, `asm/bitsperlong.h`, `asm-generic/bitops/__ffs.h`, `asm-generic/bitops/__fls.h`. In practice this places the file inside the RISC-V atomic operations and ordering primitives layer.

## Risks
- Inline assembly is a primary risk area because incorrect constraints, missing clobbers, or wrong ordering semantics can fail without obvious source-level symptoms.

## Test and Build Signals
- Build signal: behavior changes across configs such as `CONFIG_RISCV_ISA_ZBB`, `CONFIG_TOOLCHAIN_HAS_ZBB`, so cross-config architecture builds matter here.
- Symbol signal: successful builds should preserve the callable surface around `variable__ffs`, `variable__fls`, `variable_ffs`, `variable_fls`, `arch_test_and_set_bit`, `arch_test_and_clear_bit`.
- Toolchain signal: the assembler and compiler must both accept the embedded RISC-V instructions, operands, and feature-gated sequences.
- Build signal: because much of the interface is inline or macro-based, broad RISC-V kernel builds are often the strongest immediate validation.
