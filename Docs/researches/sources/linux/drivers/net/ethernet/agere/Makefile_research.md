# Research: sources/linux/drivers/net/ethernet/agere/Makefile

## Purpose
This Makefile maps the Agere ET131X Kconfig symbol to its driver object.

## Important APIs/Data Structures
- `obj-$(CONFIG_ET131X) += et131x.o` is the only object rule.

## Control Flow
Kbuild enters this directory when the parent Ethernet Makefile includes `agere/` through `CONFIG_NET_VENDOR_AGERE`. Inside the directory, `CONFIG_ET131X` determines whether `et131x.o` is compiled.

## Dependencies
The file depends on Kbuild and on `ET131X` from `agere/Kconfig`. It assumes `et131x.c` is present in the directory even though that source is outside this work item.

## Integration Points
It connects the Agere Kconfig driver symbol to the ET131X driver object.

## Risks
Object-name or symbol mismatches would prevent the ET131X driver from building. The vendor gate in the parent Makefile must be enabled for this rule to be evaluated.

## Test/Build Signals
With `CONFIG_NET_VENDOR_AGERE=y` and `CONFIG_ET131X=m`, the expected build artifact is `et131x.ko`. Built-in selection should include `et131x.o` in the Ethernet driver object set.
