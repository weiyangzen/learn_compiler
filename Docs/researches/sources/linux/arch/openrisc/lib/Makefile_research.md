# Research: sources/linux/arch/openrisc/lib/Makefile

## Purpose
Kbuild manifest for the OpenRISC architecture support library objects.

## Important APIs/Data Structures
- build outputs: `delay.o`, `string.o`, `memset.o`, `memcpy.o`

## Control Flow
GNU make evaluates the variable assignments and conditionals, then selects objects such as delay.o, string.o, memset.o, memcpy.o based on the active architecture configuration.

## Dependencies
- Selected build outputs include `delay.o`, `string.o`, `memset.o`, `memcpy.o`

## Integration Points
- Integrates the listed objects into the architecture build, with link presence and ordering determined by the surrounding `CONFIG_*` selections.
- Downstream kernel entry, MM, and library code only exists in the final image if this manifest selects it.

## Risks
Build manifests are integration-critical because wrong object selection or generated-header settings can still link while omitting essential architecture behavior.

## Test/Build Signals
The practical signal is whether Kbuild selects the intended objects and generated artifacts for a given configuration and the resulting link succeeds.
