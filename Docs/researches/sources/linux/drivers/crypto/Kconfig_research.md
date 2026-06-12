# Research: sources/linux/drivers/crypto/Kconfig

## Purpose
Defines the hardware-crypto Kconfig menu and pulls in vendor-specific submenus, including the Allwinner submenu used by the listed driver files.

## Important APIs/Data Structures
- `menuconfig CRYPTO_HW`: top-level gate for hardware crypto devices.
- `source "drivers/crypto/allwinner/Kconfig"` near the start of the submenu.
- Many vendor `config` symbols for platform accelerators, RNGs, and debug options.

## Control Flow
This file has no runtime flow. At configuration time, enabling `CRYPTO_HW` exposes this submenu, then included vendor Kconfig files define device-specific symbols. Downstream Makefiles and source compilation depend on the resulting `CONFIG_*` selections.

## Dependencies
Depends on the kernel Kconfig system and on architecture or subsystem symbols referenced by individual entries, such as `S390`, `PCI`, `PM`, or `OF`.

## Integration Points
Acts as the entry point for `drivers/crypto/allwinner/Kconfig`, which in turn controls the `sun4i-ss` and `sun8i-ce` pieces in this work item. It also defines the wider hardware-crypto environment those drivers live in.

## Risks
Configuration drift here can hide or expose entire driver families. Because this file includes vendor Kconfig fragments early, menu ordering changes can affect discoverability of platform options.

## Test/Build Signals
`make menuconfig` and resulting `.config` entries are the main signals. For this subset, successful enabling of `CRYPTO_HW` is a prerequisite for seeing the Allwinner driver symbols.
