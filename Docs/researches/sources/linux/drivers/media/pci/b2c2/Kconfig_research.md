# Research: sources/linux/drivers/media/pci/b2c2/Kconfig

## Purpose
This Kconfig fragment defines PCI support for Technisat/B2C2 Air/Sky/Cable2PC FlexCop cards and an optional debug setting for the FlexCop drivers.

## Important APIs/Data Structures
- `config DVB_B2C2_FLEXCOP_PCI` is a tristate driver option depending on `DVB_CORE && I2C`.
- `config DVB_B2C2_FLEXCOP_PCI_DEBUG` depends on the PCI driver and selects `DVB_B2C2_FLEXCOP_DEBUG`.

## Control Flow
There is no runtime control flow. The symbols control whether the PCI transport driver and common FlexCop debug support are built.

## Dependencies
- Requires DVB core and I2C because these cards use DVB frontends/tuners reached through I2C.
- Debug support depends on the PCI driver being enabled.

## Integration Points
- Sourced from the digital-TV PCI adapter section of `drivers/media/pci/Kconfig`.
- The corresponding Makefile builds `b2c2-flexcop-pci.o` and includes common B2C2 code headers.
- The debug option selects a common FlexCop debug symbol shared with non-PCI pieces.

## Risks
- Debug selection affects all B2C2 FlexCop drivers, not just the PCI transport.
- The driver depends on common B2C2 support outside this directory, so symbol changes there can break linkage.

## Test/Build Signals
- Kconfig tests should verify the PCI option is visible only with DVB core and I2C.
- Build with `DVB_B2C2_FLEXCOP_PCI=m` and with debug enabled to ensure common debug symbols and module parameters resolve.
