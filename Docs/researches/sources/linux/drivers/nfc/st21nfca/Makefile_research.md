# Research: sources/linux/drivers/nfc/st21nfca/Makefile

## Purpose

This Makefile links the ST21NFCA shared HCI core and I2C transport into the kernel build.

## Important APIs/Data Structures

- `st21nfca_hci-objs` combines `core.o`, `dep.o`, `se.o`, and `vendor_cmds.o`.
- `st21nfca_i2c-objs` builds the I2C transport from `i2c.o`.
- `obj-$(CONFIG_NFC_ST21NFCA)` and `obj-$(CONFIG_NFC_ST21NFCA_I2C)` connect Kconfig choices to kbuild objects.

## Control Flow

There is no runtime flow. Kbuild emits the shared HCI module and optional I2C module according to selected symbols.

## Dependencies

The file depends on Kbuild composite-object syntax and the Kconfig symbols in the same directory. It reflects the runtime split between a reusable HCI core and a bus-specific physical layer.

## Integration Points

The I2C module calls exported `st21nfca_hci_probe/remove` from the shared HCI module. The shared object includes target/initiator DEP logic, secure-element support, and vendor-command registration.

## Risks

Removing `dep.o`, `se.o`, or `vendor_cmds.o` from the shared object would leave HCI ops partially unimplemented. Link order is simple, but missing exports from the core object would break the transport module.

## Test/Build Signals

Build tests should compile the shared files and I2C transport together. Link errors involving `st21nfca_dep_init`, `st21nfca_se_init`, `st21nfca_vendor_cmds_init`, or `st21nfca_hci_probe` indicate Makefile/object-list issues.
