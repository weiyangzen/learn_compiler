# Research: sources/linux/drivers/net/ethernet/netronome/Makefile

## Purpose
This Makefile is the top-level Netronome Ethernet build hook. It delegates building the Netronome NFP driver subtree when `CONFIG_NFP` is enabled.

## Important APIs/Data Structures
The only build rule is `obj-$(CONFIG_NFP) += nfp/`, which tells kbuild to descend into the `nfp` directory for built-in or modular NFP builds.

## Control Flow
There is no runtime control flow. Build flow is conditional on the value of `CONFIG_NFP`: disabled omits the subtree, built-in descends as built-in, and module descends to build the module object.

## Dependencies
This file depends on the Kconfig symbol `CONFIG_NFP` from `netronome/Kconfig`. All actual object lists and feature selection are delegated to `netronome/nfp/Makefile`.

## Integration Points
The file integrates the vendor directory with the kernel Ethernet driver kbuild hierarchy. It is the parent Makefile entry that allows the NFP-specific Makefile to assemble `nfp.o`.

## Risks
Because this Makefile is minimal, the main risk is accidental omission of the `nfp/` descent, which would make all Netronome NFP code unreachable even if Kconfig enabled it. Feature-level risks are handled in the nested Makefile.

## Test/Build Signals
Build signals are direct: with `CONFIG_NFP` unset, no Netronome objects should build; with it set, kbuild should enter `drivers/net/ethernet/netronome/nfp/` and produce the NFP driver according to nested rules.
