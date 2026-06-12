# Research: sources/linux/drivers/acpi/Makefile

## Purpose
This Makefile is the build wiring for the ACPI subsystem. It decides which objects become part of the built-in `acpi.o` aggregate and which are separate modules, based on Kconfig symbols.

## Important APIs/Data Structures
The key "APIs" are kbuild assignments. `obj-$(CONFIG_ACPI)` adds core tables and the `acpi.o` umbrella. `acpi-y` collects always-built ACPI core objects. For the listed files, the important lines are `acpi-y += acpi_processor.o acpi_apd.o acpi_platform.o acpi_pnp.o acpi_lpat.o`, `acpi-$(CONFIG_ACPI_FPDT) += acpi_fpdt.o`, `acpi-$(CONFIG_ACPI_LPIT) += acpi_lpit.o`, `acpi-$(CONFIG_ACPI_PCC) += acpi_pcc.o`, `acpi-$(CONFIG_ACPI_FFH) += acpi_ffh.o`, `acpi-$(CONFIG_ACPI_MRRM) += acpi_mrrm.o`, and separate `obj-$(CONFIG_...)` lines for `ac.o`, `acpi_tad.o`, `processor.o`, `acpi_pad.o`, `acpi_extlog.o`, `acpi_configfs.o`, `acpi_ipmi.o`, and `acpi_memhotplug.o`.

## Control Flow
Kbuild evaluates the file after Kconfig selection. Conditional object lists decide whether code is built in, built as a module, or omitted. Some objects are grouped into composite modules, such as `processor-y := processor_driver.o processor_thermal.o ...`, while this file also enables compiler flags such as `-DACPI_DEBUG_OUTPUT`.

## Dependencies
All dependencies are via symbol expansion from `Kconfig`. The file also references architecture directories and ACPI subtrees (`apei/`, `pmic/`, `dptf/`, `arm64/`, `riscv/`).

## Integration Points
Every listed ACPI source file in the work item reaches the build through this file, either directly or through `acpi-y` aggregation. It is the authoritative local map from feature symbol to object artifact.

## Risks
An incorrect assignment here can change link order, module namespace, or whether an address-space handler initializes early enough. The distinction between `acpi-y` and `obj-$()` matters for init ordering and module boundaries; for example `acpi_ipmi.o` is intentionally separate because other drivers may wait for it.

## Test/Build Signals
This file is the primary build signal for the listed ACPI files. Verification is checking that enabling the corresponding Kconfig symbols produces the expected object/module names (`ac`, `processor`, `acpi_ipmi`, `acpi_pad`, etc.) and that unconditional inclusions like `acpi_apd.o` and `acpi_platform.o` stay inside core ACPI.
