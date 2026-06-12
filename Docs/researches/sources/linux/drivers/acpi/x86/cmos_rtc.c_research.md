# Research: sources/linux/drivers/acpi/x86/cmos_rtc.c

## Purpose
This file installs an ACPI address space handler for CMOS/RTC accesses and optionally creates matching platform devices for ACPI-described RTC-related devices. It bridges AML accesses in the CMOS address space to Linux’s `CMOS_READ` and `CMOS_WRITE` helpers.

## Important APIs/Data Structures
- `acpi_cmos_rtc_ids[]` matches `ACPI000E` plus `ACPI_CMOS_RTC_IDS`.
- `acpi_cmos_rtc_space_handler()` implements the ACPI handler for `ACPI_ADR_SPACE_CMOS`.
- `acpi_install_cmos_rtc_space_handler(acpi_handle handle)` installs the handler once.
- `acpi_cmos_rtc_attach()` is the ACPI scan attach callback.
- `void __init acpi_cmos_rtc_init(void)` registers the scan handler.
- `bool cmos_rtc_platform_device_present` records whether a non-TAD RTC platform device was instantiated.

## Control Flow
The init function registers `cmos_rtc_handler` with the ACPI scan core. For each matching ACPI device, `acpi_cmos_rtc_attach()` first tries to install the CMOS address space handler on that device’s handle. If successful, it calls `acpi_create_platform_device()`. Handler installation is globally one-shot through a static `cmos_rtc_space_handler_present` flag.

The address space handler validates address and buffer arguments, takes `rtc_lock`, and performs byte-wise reads or writes for the requested bit width using the MC146818-compatible CMOS helpers.

## Dependencies
- ACPI scan handler infrastructure and address space handler registration.
- RTC spinlock and CMOS access macros from `mc146818rtc`.
- ACPI platform device creation helpers.

## Integration Points
- AML that accesses the CMOS address space can succeed once the handler is installed.
- Platform devices created here allow standard driver binding for ACPI-described RTC/TAD devices.
- `cmos_rtc_platform_device_present` gives other code a simple signal that a platform RTC device exists.

## Risks
- The handler supports only addresses up to `0xff` and assumes a byte-oriented transfer model.
- Installation is global-first-wins; later matching devices do not install separate handlers.
- Failure to create the platform device is logged but treated as non-fatal after handler installation.

## Test/Build Signals
- Boot logs expose handler installation or platform-device creation failures.
- Functional validation is platform-specific: AML CMOS accesses should stop faulting, and matching ACPI RTC devices should appear as platform devices.
