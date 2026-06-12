# Research: sources/linux/drivers/gpib/cec/Makefile

## Purpose
- Builds the CEC PCI GPIB driver when `CONFIG_GPIB_CEC_PCI` is enabled.
- Maps the Kconfig symbol to `cec_gpib.o`.

## Important APIs/Data Structures
- Uses `obj-$(CONFIG_GPIB_CEC_PCI) += cec_gpib.o`.
- Contains no runtime definitions.

## Control Flow
- kbuild includes the CEC PCI source only when the matching symbol is enabled.
- Runtime probe/attach logic is implemented in the corresponding C file outside this work item.

## Dependencies
- Depends on Kconfig selecting PCI, I/O port support, GPIB common, and NEC7210 support.
- Uses shared GPIB include path from the parent Makefile.

## Integration Points
- Connects Capital Equipment Corporation PCI-488/Keithley KPCI-488 support to the GPIB build.
- Expected module output is `cec_gpib`.

## Risks
- The Makefile is small but critical; wrong object naming prevents the CEC driver from building.
- Helper dependency drift would surface only at compile or link time.

## Test/Build Signals
- Enabling `CONFIG_GPIB_CEC_PCI=m` should build `cec_gpib.ko`.
- Link errors against NEC7210 or GPIB common symbols indicate selection problems.
