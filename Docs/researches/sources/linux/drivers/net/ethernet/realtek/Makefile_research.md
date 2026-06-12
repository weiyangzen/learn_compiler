# Research: sources/linux/drivers/net/ethernet/realtek/Makefile

## Purpose

This Makefile connects Realtek Ethernet Kconfig symbols to kbuild objects and defines the composite object layout for the r8169 driver.

## Important APIs/Data Structures

- `obj-$(CONFIG_8139CP) += 8139cp.o` builds the 8139C+ driver.
- `obj-$(CONFIG_8139TOO) += 8139too.o` builds the older 8129/8130/8139 driver.
- `r8169-y += r8169_main.o r8169_firmware.o r8169_phy_config.o` defines the base r8169 composite object.
- `r8169-$(CONFIG_R8169_LEDS) += r8169_leds.o` conditionally links LED support into r8169.
- `obj-$(CONFIG_R8169) += r8169.o` builds the r8169 composite object.
- `obj-$(CONFIG_RTASE) += rtase/` descends into the RTASE subdirectory.

## Control Flow

- There is no runtime control flow.
- During kbuild evaluation, enabled symbols determine which objects or subdirectories are compiled and whether tristate objects become built-in or modules.

## Dependencies

- Depends on Kconfig symbols defined in `realtek/Kconfig`.
- Depends on kbuild composite-object rules for `r8169-y` and conditional `r8169-*` members.

## Integration Points

- Builds the source files covered in this group: `8139cp.c`, `8139too.c`, `r8169_firmware.c`, and conditionally `r8169_leds.c`.
- Also references `r8169_main.c`, `r8169_phy_config.c`, and the `rtase/` directory, which are outside this work item.

## Risks

- Removing `r8169_firmware.o` from the composite object would break firmware helper references from r8169 main/PHY code.
- Conditional LED object linkage must stay synchronized with `CONFIG_R8169_LEDS` and declarations in `r8169.h`.
- Object names must match source filenames or the selected driver silently fails to build.

## Test/Build Signals

- Build signal: `CONFIG_8139CP=m`, `CONFIG_8139TOO=m`, and `CONFIG_R8169=m` should create the corresponding modules.
- Composite signal: enabling `CONFIG_R8169_LEDS` should include `r8169_leds.o` in the r8169 link; disabling it should omit that object.
- Subdir signal: enabling `CONFIG_RTASE` should recurse into `realtek/rtase/`.
