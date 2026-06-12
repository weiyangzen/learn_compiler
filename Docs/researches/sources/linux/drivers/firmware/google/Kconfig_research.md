# Research: sources/linux/drivers/firmware/google/Kconfig

## Purpose
Defines configuration options for Google firmware drivers, including GSMI, coreboot table access, CBMEM, memconsole variants, coreboot framebuffer, and VPD.

## Important APIs/data structures
`GOOGLE_FIRMWARE` gates the menu. Notable symbols are `GOOGLE_SMI`, `GOOGLE_COREBOOT_TABLE`, `GOOGLE_CBMEM`, `GOOGLE_MEMCONSOLE`, `GOOGLE_MEMCONSOLE_X86_LEGACY`, `GOOGLE_FRAMEBUFFER_COREBOOT`, `GOOGLE_MEMCONSOLE_COREBOOT`, and `GOOGLE_VPD`.

## Control flow
Kconfig dependency resolution selects which drivers can be built. `GOOGLE_MEMCONSOLE` is selected by either legacy x86 or coreboot memconsole support.

## Dependencies
Depends on architecture and firmware interfaces such as X86, ACPI, DMI, HAS_IOMEM, and OF.

## Integration points
Feeds the Google firmware Makefile and determines which modules/built-ins expose `/sys/firmware`, coreboot bus, and EFI SMI functionality.

## Risks
Selecting leaf drivers without `GOOGLE_COREBOOT_TABLE` is blocked for coreboot consumers. GSMI is restricted to x86 ACPI DMI systems because it performs raw SMI calls.

## Test/build signals
Build matrix should verify each tristate as module and built-in where dependencies allow, especially the shared `GOOGLE_MEMCONSOLE` object.
