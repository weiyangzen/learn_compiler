# Research: sources/linux/drivers/platform/x86/intel_scu_wdt.c

## Purpose
This early platform-device helper registers the Intel MID watchdog device on supported Tangier/Merrifield-class CPUs and maps its external timer MSI/GSI to a Linux IRQ.

## Important APIs/data structures
`wdt_dev` is a platform device named `intel_mid_wdt`. `tangier_pdata` supplies a `.probe` callback that maps GSI `TANGIER_EXT_TIMER0_MSI` to an IRQ and stores it in `struct intel_mid_wdt_pdata`. The CPU ID table matches `INTEL_ATOM_SILVERMONT_MID`.

## Control flow
`register_mid_wdt()` runs as an `arch_initcall`, matches the CPU table, attaches the matched platform data to `wdt_dev`, and registers the platform device. The platform-data probe callback maps the GSI using IOAPIC helpers. Exit unregisters the platform device.

## Dependencies
The file depends on x86 CPU matching, Intel family IDs, IOAPIC IRQ mapping, platform devices, and `linux/platform_data/x86/intel-mid_wdt.h`.

## Integration points
It creates the `intel_mid_wdt` platform device consumed by the Intel MID watchdog driver. It does not implement watchdog operations itself.

## Risks
The IRQ mapping is hard-coded to GSI 12 and assumes MID IOAPIC identity behavior. If platform data is missing or IRQ mapping fails, watchdog registration cannot complete correctly.

## Test/build signals
Runtime validation is platform-device registration only on matching MID CPUs and a non-negative IRQ assigned by `tangier_probe()`. Build requires x86 IOAPIC and Intel MID watchdog platform-data definitions.
