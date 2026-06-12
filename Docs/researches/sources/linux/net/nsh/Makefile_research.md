# Research: sources/linux/net/nsh/Makefile

## Purpose
This Makefile connects the NSH protocol implementation to the kernel build system. It builds `nsh.o` when `CONFIG_NET_NSH` is enabled.

## Important APIs and Data Structures
- `obj-$(CONFIG_NET_NSH) += nsh.o` is the only build rule.
- The rule follows standard kbuild object selection semantics for built-in, module, or disabled configuration.

## Control Flow
The build system expands `obj-y`, `obj-m`, or nothing based on `CONFIG_NET_NSH`. If the option is built-in, `nsh.o` is linked into the kernel networking objects; if modular, it becomes part of the NSH module build; if disabled, `nsh.c` is skipped.

## Dependencies
The Makefile depends entirely on `CONFIG_NET_NSH`, which is declared in the adjacent Kconfig and selected by Open vSwitch in the listed OVS Kconfig.

## Integration Points
This file is the build integration point for `sources/linux/net/nsh/nsh.c`. Its output provides exported NSH helpers consumed by OVS actions and registers packet offload handling for `ETH_P_NSH`.

## Risks
There are no local conditionals for optional subfeatures, so all NSH implementation in `nsh.c` is compiled whenever the symbol is enabled. If future NSH code splits into multiple files, this Makefile must be extended or the new code will not build.

## Test and Build Signals
The expected signal is `nsh.o` appearing in the build when `CONFIG_NET_NSH=y` or `m`. A dependent Open vSwitch build should link without unresolved `nsh_push` or `nsh_pop` symbols.
