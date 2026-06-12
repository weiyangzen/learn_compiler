# Research: sources/linux/drivers/extcon/extcon-intel-mrfld.c

## Purpose
This driver reports USB role state for Intel Merrifield Basin Cove PMIC charger/USB-ID hardware. It enables PMIC software control and publishes USB host state through extcon.

## Important APIs and Data Structures
`struct mrfld_extcon_data` stores the PMIC regmap, extcon device, cached charger IRQ status, and PMIC ID. Register helpers update bit masks in Basin Cove control/status registers. `mrfld_extcon_cable[]` lists USB and charger extcon IDs, though current handling primarily updates `EXTCON_USB_HOST`.

## Control Flow
Probe obtains the PMIC regmap and IRQ, allocates/registers extcon, requests a shared threaded IRQ, reads PMIC ID, enables software control, performs initial role detection, caches charger IRQ status, unmasks charger interrupts, enables USB-ID detection, and stores driver data. IRQ handling compares current status against cached status because firmware clears the normal IRQ register, handles USB-ID changes, clears level interrupt masks, and reports handled only on meaningful changes.

## Dependencies
The file depends on Intel SoC PMIC and Merrifield PMIC headers, regmap, extcon, interrupts, and the local Intel USB-ID enum.

## Integration Points
It binds as platform driver `mrfld_bcove_pwrsrc` under the Intel PMIC MFD. It uses PMIC revision information to interpret the `USBIDSTS_GND` bit differently for A0 and B0 silicon.

## Risks
Cable/charger extcon IDs are declared but charger types are not actually published by current handlers. Role detection depends on PMIC revision-specific ID semantics. Because firmware mutates/clears IRQ status, cached status comparison is fragile across firmware behavior changes.

## Test and Build Signals
Build requires `INTEL_SOC_PMIC_MRFLD`. Runtime signals include extcon registration, software-control bit set during probe and cleared on remove, USB host state updates when USB-ID status changes, and no persistent charger-level IRQ masking issues.
