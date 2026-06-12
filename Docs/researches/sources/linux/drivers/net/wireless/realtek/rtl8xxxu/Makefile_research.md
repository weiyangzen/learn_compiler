# Research: sources/linux/drivers/net/wireless/realtek/rtl8xxxu/Makefile

## Purpose

`Makefile` defines how kbuild compiles the `rtl8xxxu` Realtek USB wireless driver. It maps the `CONFIG_RTL8XXXU` Kconfig symbol to one composite object, `rtl8xxxu.o`, and lists the common core plus all chip-specific implementation objects that make up that driver.

## Important APIs/Data Structures

- `obj-$(CONFIG_RTL8XXXU) += rtl8xxxu.o` is the kbuild rule that includes the driver when `CONFIG_RTL8XXXU` is enabled. With `m`, it produces the `rtl8xxxu` module; with `y`, it links the object into the kernel.
- `rtl8xxxu-y := core.o 8192e.o 8723b.o 8723a.o 8192c.o 8188f.o 8188e.o 8710b.o 8192f.o` defines the constituent objects for the composite driver.
- `core.o` is the shared driver body, while files such as `8723b.o` provide chip-family-specific `rtl8xxxu_fileops` and hardware tables.

## Control Flow

The Makefile has no runtime control flow. Build-time control starts with `CONFIG_RTL8XXXU`: kbuild expands `obj-y` or `obj-m` membership based on the symbol value, then builds the composite `rtl8xxxu.o` from every object listed in `rtl8xxxu-y`.

All listed chip objects are compiled into the same module when the driver is enabled. There are no per-chip Kconfig switches in this Makefile, so support for each listed chip family is controlled collectively by the single `RTL8XXXU` option.

## Dependencies

The Makefile depends on the `CONFIG_RTL8XXXU` symbol defined in the sibling `Kconfig`. It also depends on each listed source file being present and exposing symbols compatible with the shared core.

Because all chip files are included in one composite object, unresolved references from any listed object can break the full driver build. Shared declarations, register definitions, efuse structs, firmware hooks, and helper functions must remain consistent across `core.o` and all chip-specific objects.

## Integration Points

This file connects Kconfig selection to compilation. The module name promised by Kconfig, `rtl8xxxu`, is produced because the composite target is named `rtl8xxxu.o`.

`8723b.o` integration is explicit in the object list, so the RTL8723BU file operations and tables become available whenever the driver is built. The same pattern applies to `8192e.o`, `8723a.o`, `8192c.o`, `8188f.o`, `8188e.o`, `8710b.o`, and `8192f.o`.

The object list is also the build-level inventory of chip-family support for this directory. Adding or removing a chip implementation requires changing this list, and the Kconfig help text should be kept in sync with such changes.

## Risks

There is no fine-grained build isolation by chip. A compile failure in one chip-specific file prevents building the entire `rtl8xxxu` module, even for users who only need another supported device.

The object list and Kconfig support text can drift. If a chip object is added without updating Kconfig help, users may not know it exists; if help text names a chip whose object was removed, the configuration UI overstates support.

Link-time symbol conflicts are possible if chip files export non-static symbols with overlapping names. The file-specific convention of static helpers plus uniquely named exported `rtl8xxxu_fileops` instances reduces that risk, but the Makefile itself compiles all objects into one namespace.

## Test/Build Signals

A build with `CONFIG_RTL8XXXU=m` should compile each listed object and link them into `rtl8xxxu.ko`. A build with `CONFIG_RTL8XXXU=y` should include the same composite object in the kernel image. A build with the option disabled should not compile this module target.

Useful verification signals include no missing source-file errors for the listed objects, no unresolved references between `core.o` and chip objects, no duplicate exported symbols across chip files, and a resulting module name matching the Kconfig help text.
