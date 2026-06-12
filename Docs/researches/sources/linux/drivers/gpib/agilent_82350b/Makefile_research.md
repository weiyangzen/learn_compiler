# Research: sources/linux/drivers/gpib/agilent_82350b/Makefile

## Purpose
- Builds the Agilent/Keysight 82350B-family PCI GPIB driver when enabled.
- Maps `CONFIG_GPIB_AGILENT_82350B` to the single `agilent_82350b.o` object.

## Important APIs/Data Structures
- Uses `obj-$(CONFIG_GPIB_AGILENT_82350B) += agilent_82350b.o`.
- No runtime APIs or data structures are defined here.

## Control Flow
- kbuild includes `agilent_82350b.c` only when the Kconfig symbol is enabled.
- Runtime driver registration happens in the C source.

## Dependencies
- Depends on Kconfig selecting PCI, GPIB common, and TMS9914 support.
- Uses the parent GPIB include path.

## Integration Points
- Connects the 82350B-family driver to the GPIB subsystem build.
- Module output is expected to be `agilent_82350b`.

## Risks
- Source renames require a matching update here.
- If the Kconfig symbol is enabled without helper symbols, link failures will occur in the compiled object.

## Test/Build Signals
- Enabling `CONFIG_GPIB_AGILENT_82350B=m` should build `agilent_82350b.ko`.
- Compile/link failures validate dependency or object-list problems.
