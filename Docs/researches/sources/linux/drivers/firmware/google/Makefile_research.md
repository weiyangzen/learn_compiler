# Research: sources/linux/drivers/firmware/google/Makefile

## Purpose
Maps Google firmware Kconfig symbols to object files and composite objects.

## Important APIs/data structures
Rules build `gsmi.o`, `coreboot_table.o`, framebuffer, memconsole common and provider objects, `cbmem.o`, and composite `vpd-sysfs.o` from `vpd.o vpd_decode.o`.

## Control flow
Kbuild includes objects according to `CONFIG_GOOGLE_*` values. A comment notes `cbmem.o` must come after `coreboot_table.o` because it depends on the bus type.

## Dependencies
Depends on kernel kbuild, the symbols defined in `Kconfig`, and link ordering for coreboot bus providers and consumers.

## Integration points
Connects the source files in this directory to kernel builds and modules.

## Risks
Ordering-sensitive coreboot consumers can fail if link or init order changes. Shared `memconsole.o` must be present whenever either provider is selected.

## Test/build signals
Expected modules include `gsmi`, `coreboot_table`, `framebuffer-coreboot`, memconsole providers, `cbmem`, and `vpd-sysfs` depending on configuration.
