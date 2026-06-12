# Research: sources/linux/drivers/net/ethernet/socionext/Makefile

## Purpose
This Makefile connects Socionext Ethernet Kconfig symbols to the object files built by kbuild.

## Important APIs/Data Structures
- `obj-$(CONFIG_SNI_AVE) += sni_ave.o` builds the UniPhier AVE driver when enabled.
- `obj-$(CONFIG_SNI_NETSEC) += netsec.o` builds the SynQuacer NETSEC driver when enabled.

## Control Flow
kbuild expands each `obj-$()` assignment according to the resolved Kconfig value. A built-in `y` value links the object into the kernel, `m` builds a module, and unset excludes it from the build.

## Dependencies
- Depends on symbols declared in `sources/linux/drivers/net/ethernet/socionext/Kconfig`.
- Depends on the corresponding source files existing in the same directory.

## Integration Points
- Provides the build integration for `netsec.c` in this work item.
- Integrates Socionext Ethernet objects into the parent networking drivers build.

## Risks
- A mismatch between Kconfig symbol names and Makefile variables silently excludes a driver or builds it under the wrong option.
- Renaming source files requires coordinated Makefile updates.

## Test/Build Signals
- With `CONFIG_SNI_NETSEC=y` or `m`, kbuild should compile `netsec.o`.
- With `CONFIG_SNI_AVE=y` or `m`, kbuild should compile `sni_ave.o`.
- An unset symbol should produce no object for that driver.
