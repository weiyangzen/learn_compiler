# Research: sources/linux/net/bridge/netfilter/Makefile

## Purpose
This Makefile maps bridge netfilter Kconfig symbols to object files. It is the build binding for nf_tables bridge expressions, bridge connection tracking, legacy ebtables core, ebtables tables, matches, targets, and watchers.

## Important APIs/data structures
The important entries are `obj-$(CONFIG_NFT_BRIDGE_META)`, `obj-$(CONFIG_NFT_BRIDGE_REJECT)`, `obj-$(CONFIG_NF_CONNTRACK_BRIDGE)`, `obj-$(CONFIG_BRIDGE_NF_EBTABLES_LEGACY)`, and per-extension `obj-*` lines for `ebtable_*` and `ebt_*` modules.

## Control flow
Kbuild evaluates each `obj-$(CONFIG_...)` assignment and includes the object when the symbol is built-in or modular. There is no runtime control flow in this file; it establishes which compilation units are produced for each bridge netfilter feature.

## Dependencies
Dependencies are declared in the adjacent Kconfig file. This Makefile assumes those dependencies have already selected or hidden symbols appropriately.

## Integration points
It connects Kconfig choices to source files such as `ebtables.c`, `nf_conntrack_bridge.c`, `nft_meta_bridge.c`, and all ebtables match/target modules. Module names exposed to loading and packaging follow these object names.

## Risks
A missing or mismatched object assignment makes a valid Kconfig option build nothing. A stale assignment can try to build a file whose dependencies are not enabled. The legacy core object is intentionally tied to `BRIDGE_NF_EBTABLES_LEGACY`, while extension modules are tied to their individual symbols.

## Test/build signals
Build signals are `make M=net/bridge/netfilter`, `allmodconfig`, and targeted configs enabling one symbol at a time. The expected output is that each selected config produces the matching `.o` or module and no unselected bridge netfilter extension is compiled.
