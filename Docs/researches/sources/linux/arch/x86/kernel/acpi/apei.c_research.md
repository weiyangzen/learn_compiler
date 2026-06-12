# Research: sources/linux/arch/x86/kernel/acpi/apei.c

## Purpose
Implements the x86 architecture hooks that connect ACPI APEI firmware-first error handling to the x86 machine-check subsystem.

## Important APIs/Data Structures
The exported functions are `arch_apei_enable_cmcff()`, `arch_apei_report_mem_error()`, and `arch_apei_report_x86_error()`.

## Control Flow
`arch_apei_enable_cmcff()` first checks `CONFIG_X86_MCE`, casts the HEST header to `acpi_hest_ia_corrected`, records the firmware threshold, verifies firmware-first corrected-error mode and the presence of hardware banks, then disables each listed machine-check bank so firmware-first handling owns corrected errors. `arch_apei_report_mem_error()` forwards memory error records to `apei_mce_report_mem_error()` when MCE support is enabled. `arch_apei_report_x86_error()` delegates processor-context error reporting to `apei_smca_report_x86_error()`.

## Dependencies
Includes `<acpi/apei.h>`, `<asm/mce.h>`, and `<asm/tlbflush.h>`. It depends on ACPI HEST structures, APEI reporting helpers, and x86 machine-check control routines such as `mce_save_apei_thr_limit()` and `mce_disable_bank()`.

## Integration Points
This file is the x86-specific adapter between generic ACPI APEI parsing and x86 MCA/SMCA reporting. It is built when `CONFIG_ACPI_APEI` is enabled via `arch/x86/kernel/acpi/Makefile`.

## Risks
Firmware-first corrected-error handling is delicate: disabling the wrong banks or accepting malformed HEST information can interfere with hardware error reporting. The code also assumes the HEST payload layout and bank count are valid enough for linear iteration.

## Test/Build Signals
Build signal is inclusion only under `CONFIG_ACPI_APEI`, with additional behavior guarded by `CONFIG_X86_MCE`. Runtime signal is successful firmware-first corrected-error enablement and coherent APEI/MCE error reporting on supported systems.
