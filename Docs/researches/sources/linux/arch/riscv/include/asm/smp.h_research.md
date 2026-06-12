# Research: sources/linux/arch/riscv/include/asm/smp.h

## Purpose
Provides RISC-V platform or firmware-facing definitions for `smp.h`.

## Important APIs/Data Structures
- Callable helpers and entry points include `show_ipi_stats`, `setup_smp`, `arch_send_call_function_ipi_mask`, `arch_send_call_function_single_ipi`, `riscv_hartid_to_cpuid`, `riscv_ipi_enable`.
- Key types or ABI containers include `struct seq_file`, `struct cpumask`.
- Notable constants or macros include `_ASM_RISCV_SMP_H`, `INVALID_HARTID`, `cpuid_to_hartid_map`, `raw_smp_processor_id`.

## Control Flow
Most behavior is inline or macro-expanded rather than dispatched through a standalone object file. Callers include the header and then use helpers such as `show_ipi_stats`, `setup_smp`, `arch_send_call_function_ipi_mask`, `arch_send_call_function_single_ipi`, `riscv_hartid_to_cpuid`, `riscv_ipi_enable` to fold RISC-V policy directly into the call site. Config guards such as `CONFIG_SMP`, `CONFIG_HOTPLUG_CPU` select variants.

## Dependencies
- Explicit includes: `linux/cpumask.h`, `linux/irqreturn.h`, `linux/thread_info.h`, `linux/jump_label.h`.
- Compile-time behavior is gated by `CONFIG_SMP`, `CONFIG_HOTPLUG_CPU`.

## Integration Points
Integrated with architecture boot, firmware, SMP, ACPI/PCI, or platform-discovery code in `arch/riscv/kernel` and generic subsystems that need a RISC-V-specific contract.

## Risks
The risk is usually a firmware or platform contract mismatch: wrong ids, topology assumptions, or callback shapes can leave the kernel talking past the platform it is running on.

## Test/Build Signals
This header is mostly compile-time validated. The most relevant build/runtime coverage appears when `CONFIG_SMP`, `CONFIG_HOTPLUG_CPU` is enabled and the corresponding RISC-V code paths are compiled or exercised.
