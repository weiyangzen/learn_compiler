# Research: sources/linux/drivers/net/ethernet/i825xx/Makefile

## Purpose
This Makefile maps Intel 82586/82593/82596 family Kconfig symbols to the object files built by kbuild.

## Important APIs and Data Structures
There are no C APIs. The important build rules are `obj-$(CONFIG_ARM_ETHER1) += ether1.o`, `obj-$(CONFIG_SUN3_82586) += sun3_82586.o`, `obj-$(CONFIG_LASI_82596) += lasi_82596.o`, `obj-$(CONFIG_SNI_82596) += sni_82596.o`, and mappings from both `CONFIG_MVME16x_NET` and `CONFIG_BVME6000_NET` to `82596.o`.

## Control Flow
kbuild expands each `obj-*` line according to the resolved config value. Built-in selections add objects to the built-in driver list; module selections build loadable modules where the config permits modules.

## Dependencies
The file depends on Kconfig symbols defined in the sibling `Kconfig`. Source-level dependencies are handled by each C file and architecture config.

## Integration Points
The shared `82596.c` object is selected by two board symbols and uses preprocessor checks to enable MVME16x and/or BVME6000 behavior. `lasi_82596.c` and `sni_82596.c` include `lib82596.c` directly, so there is no separate `lib82596.o` target.

## Risks
Mapping two config symbols to the same object means combined built-in configurations must be supported by preprocessor logic. Direct inclusion of `lib82596.c` by wrappers means adding `lib82596.o` separately would create duplicate symbols.

## Test/Build Signals
Build validation is kbuild selecting the expected object for each config. Cross-architecture builds should verify that unsupported architecture headers are not pulled in by a wrongly selected object.
