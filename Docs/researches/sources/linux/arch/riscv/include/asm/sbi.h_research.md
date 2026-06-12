# Research: sources/linux/arch/riscv/include/asm/sbi.h

## Purpose
Defines the Supervisor Binary Interface ids, PMU/event encodings, shared structs, and helper declarations that let the kernel talk to RISC-V firmware.

## Important APIs/Data Structures
- Callable helpers and entry points include `sbi_init`, `__sbi_base_ecall`, `__sbi_ecall`, `sbi_console_putchar`, `sbi_console_getchar`, `sbi_get_mvendorid`.
- Key types or ABI containers include `enum sbi_ext_id`, `enum sbi_ext_base_fid`, `enum sbi_ext_time_fid`, `enum sbi_ext_ipi_fid`, `enum sbi_ext_rfence_fid`, `enum sbi_ext_hsm_fid`.
- Notable constants or macros include `_ASM_RISCV_SBI_H`, `SBI_HSM_SUSP_BASE_MASK`, `SBI_HSM_SUSP_NON_RET_BIT`, `SBI_HSM_SUSP_PLAT_BASE`, `SBI_HSM_SUSPEND_RET_DEFAULT`, `SBI_HSM_SUSPEND_RET_PLATFORM`.

## Control Flow
Most behavior is inline or macro-expanded rather than dispatched through a standalone object file. Callers include the header and then use helpers such as `sbi_init`, `__sbi_base_ecall`, `__sbi_ecall`, `sbi_console_putchar`, `sbi_console_getchar`, `sbi_get_mvendorid` to fold RISC-V policy directly into the call site. Config guards such as `CONFIG_RISCV_SBI`, `CONFIG_RISCV_SBI_V01`, `CONFIG_SMP` select variants.

## Dependencies
- Explicit includes: `linux/types.h`, `linux/cpumask.h`, `linux/jump_label.h`.
- Compile-time behavior is gated by `CONFIG_RISCV_SBI`, `CONFIG_RISCV_SBI_V01`, `CONFIG_SMP`.

## Integration Points
Integrated with architecture boot, firmware, SMP, ACPI/PCI, or platform-discovery code in `arch/riscv/kernel` and generic subsystems that need a RISC-V-specific contract.

## Risks
The risk is usually a firmware or platform contract mismatch: wrong ids, topology assumptions, or callback shapes can leave the kernel talking past the platform it is running on.

## Test/Build Signals
This header is mostly compile-time validated. The most relevant build/runtime coverage appears when `CONFIG_RISCV_SBI`, `CONFIG_RISCV_SBI_V01`, `CONFIG_SMP` is enabled and the corresponding RISC-V code paths are compiled or exercised.
