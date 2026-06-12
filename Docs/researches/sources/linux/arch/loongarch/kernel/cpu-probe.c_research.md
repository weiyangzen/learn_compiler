# Research: sources/linux/arch/loongarch/kernel/cpu-probe.c

## Purpose
Discovers LoongArch CPU identity, ISA extensions, address-space limits, SIMD/FPU capability state, and exported CPU feature variables during boot.

## Important APIs/Data Structures
Key types: `cpuinfo_loongarch`, `device`, `device_attribute`. Key entry points: `enable_fpu`, `write_fcsr`, `write_csr_euen`, `get_option`, `set_isa`, `set_cpu_asid_mask`, `smp_processor_id`, `set_elf_platform`, `cpu_probe_common`, `per_cpu_trap_init`. Exported symbols: `elf_hwcap`, `vm_map_base`, `__ua_limit`.

## Control Flow
Main functions in this unit include `enable_fpu`, `write_fcsr`, `write_csr_euen`, `get_option`, `set_isa`, `set_cpu_asid_mask`, `smp_processor_id`, `set_elf_platform`, `cpu_probe_common`, `per_cpu_trap_init`. Initialization hooks visible in-file are `arch_initcall(cpu_final_simd);`. Boot sequencing parses optional early parameters, reads CPUCFG/CSR state, derives ISA and address-space properties, updates exported capability variables, and finalizes SIMD/FPU enablement through init hooks. Compile/runtime behavior is partitioned by configuration symbols such as `CONFIG_32BIT`, `CONFIG_CPU_HAS_LSX`, `CONFIG_CPU_HAS_LASX`, `CONFIG_CPU_HAS_LBT`, `CONFIG_64BIT`.

## Dependencies
Direct dependencies visible in this file include `linux/init.h`, `linux/kernel.h`, `linux/ptrace.h`, `linux/cpu.h`, `linux/smp.h`, `linux/stddef.h`, `linux/export.h`, `linux/printk.h`, `linux/uaccess.h`, `asm/cpu-features.h`. Important configuration gates are `CONFIG_32BIT`, `CONFIG_CPU_HAS_LSX`, `CONFIG_CPU_HAS_LASX`, `CONFIG_CPU_HAS_LBT`, `CONFIG_64BIT`.

## Integration Points
Integration is explicit through exported symbols `elf_hwcap`, `vm_map_base`, `__ua_limit`, which other kernel units can bind to directly. The file also hooks into boot through `arch_initcall(cpu_final_simd);`. Integration is mainly through nearby architecture code that includes this header or links this object into the LoongArch kernel image.

## Risks
The file sits close to architecture bring-up and ABI boundaries, so small definition changes can have system-wide effects. Configuration splits increase review risk because some paths are only compiled or exercised under subsets such as `CONFIG_32BIT`, `CONFIG_CPU_HAS_LSX`, `CONFIG_CPU_HAS_LASX`, `CONFIG_CPU_HAS_LBT`, `CONFIG_64BIT`.

## Test/Build Signals
Useful signals are successful compile/link plus subsystem-specific runtime paths exercising the exported hooks. Because the file registers init hooks, boot logs and init sequencing are direct validation points.
