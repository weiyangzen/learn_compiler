# Research: sources/linux/arch/loongarch/power/suspend.c

## Purpose
This file implements the common LoongArch suspend/resume state-save path for system sleep and bridges into the low-level firmware/BIOS suspend routine.

## Important APIs/data structures
- `loongarch_common_suspend()` and `loongarch_common_resume()`.
- `loongarch_acpi_suspend()`.
- `struct saved_registers` holding `ecfg`, `euen`, `pwctl0`, `pwctl1`, `pgd`, `kpgd`, and `pcpu_base`.
- Global `loongarch_suspend_addr`.

## Control flow
- `loongarch_common_suspend()` saves the time counter, page-table root CSRs, page-walker configuration CSRs, exception config, EUEN, percpu base, and copies `loongson_sysconf.suspend_addr` into `loongarch_suspend_addr`.
- `loongarch_acpi_suspend()` enables GPE and PCI wakeups, calls the common suspend hook, enters the architecture-specific firmware suspend routine via `loongarch_suspend_enter()`, and then resumes through `loongarch_common_resume()`.
- `loongarch_common_resume()` syncs the counter, flushes the full TLB, restores the main exception vector CSRs, reinstalls saved page-table and page-walker CSRs, and restores percpu base.

## Dependencies
- ACPI wake helpers from `platform.c`.
- Timekeeping, TLB, and CSR access helpers.
- Low-level suspend routine `loongarch_suspend_enter()` from `suspend_asm.S`.

## Integration points
- Supplies the architecture-specific implementation used by the system suspend framework on LoongArch.
- Depends on vector symbols `eentry` and `tlbrentry` having been initialized earlier by exception/TLB setup.

## Risks
- Resume correctness depends on restoring both page-table roots and page-walker control registers before normal execution continues.
- The suspend path assumes `loongson_sysconf.suspend_addr` was initialized correctly during platform setup.

## Test/build signals
- Runtime signals: successful S3 suspend/resume, restored exception vectors, and no stale-TLB or wrong-page-table behavior after wake.
