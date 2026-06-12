# Research: sources/linux/drivers/net/ethernet/adaptec/Makefile

## Purpose
This Makefile maps the Adaptec Starfire Kconfig option to its driver object.

## Important APIs/Data Structures
- `obj-$(CONFIG_ADAPTEC_STARFIRE) += starfire.o` is the only object rule.

## Control Flow
Kbuild enters this directory when the parent Ethernet Makefile includes `adaptec/` through `CONFIG_NET_VENDOR_ADAPTEC`. It then builds `starfire.o` only if `CONFIG_ADAPTEC_STARFIRE` is enabled.

## Dependencies
The file depends on Kbuild and the `ADAPTEC_STARFIRE` symbol from `adaptec/Kconfig`. It assumes `starfire.c` exists in the directory.

## Integration Points
It connects Adaptec Kconfig selection to the PCI Starfire driver implementation.

## Risks
Any source rename, object split, or symbol rename requires a matching Makefile update. If the vendor directory is not entered, this rule cannot build the object even if the driver symbol is set unexpectedly.

## Test/Build Signals
With `CONFIG_NET_VENDOR_ADAPTEC=y` and `CONFIG_ADAPTEC_STARFIRE=m`, the expected output is a `starfire.ko` module. Built-in selection should include `starfire.o` in the kernel Ethernet objects.
