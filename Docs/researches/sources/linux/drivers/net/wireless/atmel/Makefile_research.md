# Research: sources/linux/drivers/net/wireless/atmel/Makefile

## Purpose

This Makefile connects the Atmel wireless Kconfig symbol to the kernel object build. It builds the at76c50x USB wireless driver object when `CONFIG_AT76C50X_USB` is enabled as built-in or module.

## Important APIs and Data Structures

- `obj-$(CONFIG_AT76C50X_USB) += at76c50x-usb.o` is the only build rule.
- The `obj-*` kernel build variable controls whether the object is omitted, built into the kernel, or built as a module depending on the Kconfig symbol value.

## Control Flow

During kbuild evaluation, `CONFIG_AT76C50X_USB` expands to `y`, `m`, or empty. With `y`, `at76c50x-usb.o` is added to built-in objects for this directory. With `m`, it is added to module objects. With the symbol unset, no Atmel driver object is built from this Makefile.

## Dependencies

The Makefile depends on `sources/linux/drivers/net/wireless/atmel/Kconfig` defining `CONFIG_AT76C50X_USB`. That Kconfig symbol depends on `MAC80211 && USB` and selects `FW_LOADER`, but this Makefile does not restate those dependencies.

It also depends on the source files that produce `at76c50x-usb.o`, primarily the local `at76c50x-usb.c` and its header, as discovered from the same directory listing.

## Integration Points

- Kernel directory recursion must include this Makefile from the parent wireless driver Makefile.
- `CONFIG_AT76C50X_USB` is the interface between Kconfig and kbuild.
- The resulting object is the build artifact for the Atmel at76c50x USB wireless driver.

## Risks

- The rule is intentionally minimal; any future split into multiple objects would require converting the rule to a composite-object form.
- If the Kconfig symbol is renamed without updating this Makefile, the driver will silently stop building.
- If source filenames change, `at76c50x-usb.o` must be updated to match the new object target.

## Test and Build Signals

- With `CONFIG_AT76C50X_USB=y`, a kernel build should include `at76c50x-usb.o` in built-in objects for the Atmel wireless directory.
- With `CONFIG_AT76C50X_USB=m`, the build should produce an at76c50x USB driver module.
- With `CONFIG_AT76C50X_USB` unset, this directory contributes no object from this Makefile.
- There are no direct tests in the Makefile; validation is through kbuild output and module/built-in artifact presence.
