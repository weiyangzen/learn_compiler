# Research: sources/linux/drivers/net/ethernet/myricom/Kconfig

## Purpose

This Kconfig file exposes Myricom Ethernet support and the Myri-10G driver options, including optional Direct Cache Access support.

## Important APIs/data structures

- `NET_VENDOR_MYRI` gates the Myricom vendor menu and depends on `PCI && INET`.
- `MYRI10GE` is the tristate for the Myri-10G Ethernet driver and selects `FW_LOADER` and `CRC32`.
- `MYRI10GE_DCA` enables Direct Cache Access support when `MYRI10GE` and `DCA` are compatible.

## Control flow

- Enabling the vendor option exposes `MYRI10GE`.
- Enabling `MYRI10GE` allows built-in or module builds and exposes `MYRI10GE_DCA` when DCA dependencies permit it.
- Kbuild consumes `CONFIG_MYRI10GE` and conditional compilation consumes `CONFIG_MYRI10GE_DCA`.

## Dependencies

- Requires PCI and INET at the vendor and driver level.
- Selects firmware loader because `myri10ge.c` requests firmware files.
- Selects CRC32 because firmware upload verifies CRC.
- Optional DCA depends on avoiding a built-in driver with modular DCA.

## Integration points

- Drives the Myricom Makefiles and conditional DCA code in `myri10ge.c`.
- Exposes the module name `myri10ge` and firmware dependency to kernel configuration.

## Risks

- Firmware loader is mandatory for normal firmware loading; fallback adoption still depends on compatible running firmware.
- DCA dependency logic must prevent impossible link combinations.
- The help URL is historical and may not reflect current firmware distribution, so runtime firmware packaging remains a deployment risk.

## Test/build signals

- `CONFIG_MYRI10GE=m` should build `myri10ge.ko`.
- Enabling `CONFIG_MYRI10GE_DCA` should compile the DCA notifier/setup paths.
- Disabling the vendor symbol should hide the child options.
