# Research: sources/linux/drivers/net/ethernet/smsc/Kconfig

## Purpose

`Kconfig` defines the build-time configuration menu for SMC/SMSC/Western Digital Ethernet drivers. It provides the vendor gate `NET_VENDOR_SMSC` and selectable symbols for the SMC91x, EPIC/100, SMSC911x/LAN921x, architecture hook support, and SMSC9420 drivers.

## Important APIs And Data Structures

- `config NET_VENDOR_SMSC` is the vendor-level boolean that controls whether the SMSC driver submenu is shown.
- `config SMC91X` is a tristate for SMC 91C9x/91C1xxx support; it selects `CRC32` and `MII`, depends on supported architectures or `COMPILE_TEST`, and requires `GPIOLIB` when Open Firmware is used.
- `config EPIC100` is a PCI-only tristate for the SMC EtherPower II / SMC83c17x EPIC/100 driver; it selects `CRC32` and `MII`.
- `config SMSC911X` is a HAS_IOMEM-based tristate for LAN911x/LAN921x embedded Ethernet; it selects `CRC32`, `MII`, and `PHYLIB`.
- `config SMSC911X_ARCH_HOOKS` is a hidden architecture hook switch depending on `SMSC911X`.
- `config SMSC9420` is a PCI tristate for LAN9420; it selects `CRC32`, `PHYLIB`, and `SMSC_PHY`.

## Control Flow

Kconfig has no runtime control flow. Its selection flow is: expose the vendor menu only when `NET_VENDOR_SMSC` is possible, enter the `if NET_VENDOR_SMSC` block, then allow individual driver symbols to be built in, modular, or disabled according to their dependencies.

## Dependencies

- Architecture dependencies limit visibility for `NET_VENDOR_SMSC` and `SMC91X`.
- Driver symbols select shared networking helper libraries such as `CRC32`, `MII`, `PHYLIB`, and `SMSC_PHY`.
- `SMSC911X_ARCH_HOOKS` depends on `SMSC911X` and exists for platform/architecture override hooks rather than user selection.

## Integration Points

- The symbols defined here are consumed by the local `Makefile` to decide whether to build `smc91x.o`, `epic100.o`, `smsc911x.o`, and `smsc9420.o`.
- The help text points users to driver documentation and kernel module documentation for module builds.
- Architecture Kconfig files may enable `SMSC911X_ARCH_HOOKS` to provide interrupt/MAC-address hooks for the LAN911x path.

## Risks

- Overly narrow architecture dependencies can hide valid devices from `COMPILE_TEST` or new platforms.
- Missing `select` dependencies would surface as link or compile errors in the corresponding driver.
- Because `NET_VENDOR_SMSC=n` only hides child questions, users may misinterpret it as directly disabling code rather than controlling submenu visibility.

## Test/Build Signals

- `oldconfig`, `menuconfig`, or `allmodconfig` should show valid symbol visibility and dependency resolution.
- Enabling each tristate as `m` should produce the corresponding module name described in help text.
- Build validation should cover `SMC91X`, `EPIC100`, `SMSC911X`, and `SMSC9420` independently and with `COMPILE_TEST`.
