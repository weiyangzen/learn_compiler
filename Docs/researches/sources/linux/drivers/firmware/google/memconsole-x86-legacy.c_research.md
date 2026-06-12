# Research: sources/linux/drivers/firmware/google/memconsole-x86-legacy.c

## Purpose
Finds legacy Google BIOS memory-console structures in EBDA on x86 systems and exposes the captured firmware console log.

## Important APIs/data structures
`biosmemcon_ebda` supports v1 and v2 layouts with different magic values. Globals hold the virtual base address and length used by the common memconsole read callback.

## Control flow
Init checks DMI for Google Inc., scans the EBDA byte-by-byte for v1 or v2 signatures, sets base and length according to the matched format, calls `memconsole_setup()`, and creates sysfs through `memconsole_sysfs_init()`. Exit removes common sysfs.

## Dependencies
Uses x86 EBDA helpers, DMI, ACPI include context, physical-to-virtual mapping, and `memconsole.h`.

## Integration points
Alternative provider for the shared `memconsole.c` sysfs file `/sys/firmware/log`.

## Risks
EBDA parsing trusts legacy firmware structure fields. v2 length is computed from start/end and can be wrong if firmware is corrupt. The scanner is DMI-limited but still operates on low memory.

## Test/build signals
Built with `CONFIG_GOOGLE_MEMCONSOLE_X86_LEGACY`. Runtime logs indicate whether an EBDA console structure was found and sysfs exposes the log.
