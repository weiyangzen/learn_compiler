# Research: sources/linux/drivers/misc/pvpanic/pvpanic.h

## Purpose
Defines the small internal interface shared between pvpanic transport drivers and the common pvpanic core.

## Important APIs/Data Structures
Declares `devm_pvpanic_probe(struct device *dev, void __iomem *base)` and `pvpanic_dev_groups`. Forward declarations cover `struct attribute_group` and `struct device`.

## Control Flow
No runtime control flow is present. The header establishes that transports map the hardware register and then call the common managed probe helper.

## Dependencies
Depends on compiler type definitions for `__iomem` annotations and generic device/sysfs types.

## Integration Points
Included by `pvpanic.c`, `pvpanic-mmio.c`, and `pvpanic-pci.c` to share the common probe and sysfs group declarations.

## Risks
This interface assumes a single byte-wide register-like base is sufficient for all transports. Any future transport needing richer setup would require extending this contract.

## Test/Build Signals
Build signal is successful compilation of both pvpanic transports against the common core declarations.
