# Research: sources/linux/drivers/input/misc/axp20x-pek.c

## Purpose
This file implements the power-enable-key input driver for X-Powers AXP20x/AXP221-class PMICs. It reports `KEY_POWER` from PMIC rising/falling edge interrupts and exposes sysfs controls for startup and shutdown press-duration settings.

## Important APIs and Data Structures
`struct axp20x_time` maps user-visible milliseconds to register indices. `struct axp20x_info` groups startup/shutdown timing tables and bit masks for a PMIC family. `struct axp20x_pek` stores the parent `axp20x_dev`, input device, timing info, and virtual IRQs.

Important functions include `axp20x_show_attr()`, `axp20x_store_attr()`, `axp20x_pek_irq()`, `axp20x_pek_probe_input_device()`, `axp20x_pek_should_register_input()`, probe, and PM suspend/resume hooks.

## Control Flow
Probe selects timing data from the platform ID, allocates state, gets parent MFD data, conditionally registers the input device, stores driver data, and exposes attribute groups from the driver declaration. Input setup resolves `PEK_DBR` and `PEK_DBF` regmap IRQs, creates the input device, requests both IRQs, registers the device, and enables wakeup.

The IRQ handler reports press on falling edge (`PEK_DBF`) and release on rising edge (`PEK_DBR`). Sysfs reads decode the timing fields from `AXP20X_PEK_KEY`; writes choose the nearest supported time and update masked bits. Suspend enables IRQ wake when the device may wake the system or disables IRQs otherwise; resume reverses that. AXP288 resume-noirq clears pending wake power-key interrupts.

## Dependencies
The driver depends on the AXP20x MFD, regmap/regmap-irq, input, IRQ helpers, ACPI helpers, x86 SoC detection, and platform device IDs.

## Integration Points
It binds to platform IDs `axp20x-pek` and `axp221-pek` from an AXP MFD parent. On Cherry Trail AXP288 systems it may suppress input registration when another ACPI GPIO button driver handles the same power button.

## Risks
The duplicate-input suppression is platform-specific and depends on ACPI IDs and `CONFIG_INPUT_SOC_BUTTON_ARRAY`. Sysfs timing writes silently choose the closest supported value, which is convenient but may surprise tests expecting exact rejection. The `phys` string is a legacy hard-coded value.

## Test and Build Signals
Build requires AXP20x MFD and regmap IRQ support. Runtime tests should verify press/release IRQ mapping, sysfs startup/shutdown readback and nearest-value writes, conditional input suppression on AXP288 Cherry Trail systems, wakeup IRQ behavior across suspend/resume, and resume-noirq interrupt clearing.
