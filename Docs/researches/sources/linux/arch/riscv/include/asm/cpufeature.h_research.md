# Research: sources/linux/arch/riscv/include/asm/cpufeature.h

## Purpose
This header provides CPU feature discovery and capability plumbing for the RISC-V Linux port, with its visible interface centered on `unaligned_ctl_available`, `misaligned_traps_can_delegate`, `has_fast_unaligned_accesses`, `riscv_cpu_has_extension_likely`. Most of its value is in defining architecture contracts that surrounding kernel code consumes.

## Important APIs and Data Structures
- Key callable symbols or inline helpers: `unaligned_ctl_available`, `misaligned_traps_can_delegate`, `has_fast_unaligned_accesses`, `riscv_cpu_has_extension_likely`, `riscv_cpu_has_extension_unlikely`, `cpu_supports_shadow_stack`, `cpu_supports_indirect_br_lp_instr`, `unaligned_access_init`, `cpu_online_unaligned_access_init`, `unaligned_emulation_finish`.
- Important data shapes include structs `struct riscv_cpuinfo`, `struct riscv_isainfo`, `struct seq_operations`, `struct work_struct`, `struct riscv_isa_ext_data`.
- Notable macros/constants: `_ASM_CPUFEATURE_H`, `_RISCV_ISA_EXT_DATA`, `__RISCV_ISA_EXT_DATA`, `__RISCV_ISA_EXT_DATA_VALIDATE`, `__RISCV_ISA_EXT_BUNDLE`, `__RISCV_ISA_EXT_BUNDLE_VALIDATE`, `__RISCV_ISA_EXT_SUPERSET`, `__RISCV_ISA_EXT_SUPERSET_VALIDATE`.

## Control Flow
This file exposes behavior through helpers such as `unaligned_ctl_available`, `misaligned_traps_can_delegate`, `has_fast_unaligned_accesses`, `riscv_cpu_has_extension_likely`, `riscv_cpu_has_extension_unlikely`, `cpu_supports_shadow_stack`, which surrounding architecture or subsystem code calls in context. The main control split is compile-time selection through ifndef  _ASM_CPUFEATURE_H, if  defined(CONFIG_RISCV_SCALAR_MISALIGNED), if  defined(CONFIG_RISCV_MISALIGNED), if  defined(CONFIG_RISCV_VECTOR_MISALIGNED), if  defined(CONFIG_RISCV_PROBE_UNALIGNED_ACCESS).

## Dependencies
- Direct includes: `linux/bitmap.h`, `linux/jump_label.h`, `linux/workqueue.h`, `linux/kconfig.h`, `linux/percpu-defs.h`, `linux/threads.h`, `asm/hwcap.h`, `asm/cpufeature-macros.h`.
- Important build-time gates: `CONFIG_RISCV_SCALAR_MISALIGNED`, `CONFIG_RISCV_MISALIGNED`, `CONFIG_RISCV_VECTOR_MISALIGNED`, `CONFIG_RISCV_PROBE_UNALIGNED_ACCESS`.

## Integration Points
Integration happens through callers of `unaligned_ctl_available`, `misaligned_traps_can_delegate`, `has_fast_unaligned_accesses`, `riscv_cpu_has_extension_likely`, `riscv_cpu_has_extension_unlikely`; neighbor headers such as `linux/bitmap.h`, `linux/jump_label.h`, `linux/workqueue.h`, `linux/kconfig.h`, `linux/percpu-defs.h`; type contracts like `struct riscv_cpuinfo`, `struct riscv_isainfo`, `struct seq_operations`, `struct work_struct`, `struct riscv_isa_ext_data`. In practice this places the file inside the RISC-V CPU feature discovery and capability plumbing layer.

## Risks
- The dominant risk is contract drift: most of the surface here is consumed indirectly through inlining, macro expansion, or transitive inclusion.

## Test and Build Signals
- Build signal: behavior changes across configs such as `CONFIG_RISCV_SCALAR_MISALIGNED`, `CONFIG_RISCV_MISALIGNED`, `CONFIG_RISCV_VECTOR_MISALIGNED`, `CONFIG_RISCV_PROBE_UNALIGNED_ACCESS`, so cross-config architecture builds matter here.
- Symbol signal: successful builds should preserve the callable surface around `unaligned_ctl_available`, `misaligned_traps_can_delegate`, `has_fast_unaligned_accesses`, `riscv_cpu_has_extension_likely`, `riscv_cpu_has_extension_unlikely`, `cpu_supports_shadow_stack`.
- Build signal: because much of the interface is inline or macro-based, broad RISC-V kernel builds are often the strongest immediate validation.
