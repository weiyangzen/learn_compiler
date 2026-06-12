# Research: sources/linux/drivers/acpi/riscv/Kconfig

## Purpose
This Kconfig fragment exposes RISC-V-specific ACPI options under `drivers/acpi/riscv/`. In the listed subset it only declares the boolean `ACPI_RIMT` symbol.

## Important APIs/Data Structures
- `config ACPI_RIMT` is the only symbol in this file.

## Control Flow
- There is no runtime control flow; the file participates in kernel configuration resolution.
- Enabling `ACPI_RIMT` gates compilation of the RISC-V RIMT IOMMU mapping code.

## Dependencies
- The file itself declares no explicit dependencies here; any constraints are imposed by the surrounding Kconfig inclusion context.

## Integration Points
- `sources/linux/drivers/acpi/riscv/Makefile` consumes `CONFIG_ACPI_RIMT` to include `rimt.o`.
- `init.c` uses `IS_ENABLED(CONFIG_ACPI_RIMT)` to call `riscv_acpi_rimt_init()`.

## Risks
- Because the symbol is bare in this fragment, incorrect inclusion or missing higher-level dependencies could expose it in unintended configs.

## Test/Build Signals
- Build verification is straightforward: toggling `CONFIG_ACPI_RIMT` should only affect whether `rimt.o` is compiled and the runtime init hook is active.
