# Research: sources/linux/drivers/ntb/hw/amd/Kconfig

## Purpose
This file defines the AMD NTB hardware driver configuration option.

## Important APIs/Data Structures
The key symbol is `NTB_AMD`, a tristate named "AMD Non-Transparent Bridge support".

## Control Flow
When selected, `CONFIG_NTB_AMD` allows the AMD hardware Makefile to build `ntb_hw_amd.o`. It is visible through the hardware Kconfig aggregator under the NTB menu.

## Dependencies
`NTB_AMD` depends on `X86_64`, in addition to the parent NTB menu context.

## Integration Points
This symbol drives `drivers/ntb/hw/amd/Makefile` and enables the PCI driver implemented in `ntb_hw_amd.c`.

## Risks
The dependency excludes non-x86_64 builds even if the code could be compiled for test purposes. The help text specifically mentions capable Zeppelin hardware, while the PCI ID table in the driver covers several AMD/Hygon IDs.

## Test/Build Signals
Kconfig tests should verify visibility on x86_64 with `NTB` enabled, invisibility on non-x86_64 targets, and correct build of `ntb_hw_amd.o` for `m` or `y`.
