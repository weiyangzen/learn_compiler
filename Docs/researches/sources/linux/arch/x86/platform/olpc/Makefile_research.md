# Research: sources/linux/arch/x86/platform/olpc/Makefile

## Purpose
This Makefile groups the OLPC platform support objects for XO-1 and XO-1.5 systems.

## Important APIs/Data Structures
- `obj-$(CONFIG_OLPC) += olpc.o olpc_ofw.o olpc_dt.o` builds the shared platform, OFW, and device-tree support.
- Separate symbols enable XO-1 PM, RTC, and SCI support plus XO-1.5 SCI support.

## Control Flow
- Kbuild selects shared and model-specific objects according to the enabled OLPC configuration symbols.

## Dependencies
- Depends on several OLPC-specific Kconfig symbols defined elsewhere.

## Integration Points
- This is the build-time junction for all OLPC x86 platform files in the directory.

## Risks
- The split symbols mean an image can intentionally include only subsets of OLPC support; missing pieces will reduce functionality rather than fail build-time linkage.

## Test/Build Signals
- Object inclusion in the built image is the main signal.
