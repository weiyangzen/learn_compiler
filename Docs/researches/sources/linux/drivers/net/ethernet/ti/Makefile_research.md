# Research: sources/linux/drivers/net/ethernet/ti/Makefile

## Purpose

This Makefile maps TI Ethernet Kconfig symbols to Kbuild objects. It describes composite modules for CPSW, AM65 CPSW NUSS, Keystone NETCP, and ICSSG PRU Ethernet, and it wires optional QoS and switchdev objects into the relevant composites.

## Important APIs/Data Structures

- `ti-cpsw-common-y`, `ti-cpsw-priv-y`, `ti-cpsw-ale-y`, and `ti-cpsw-sl-y` define shared CPSW object groups used by multiple drivers.
- `ti_cpsw-y := cpsw.o` and `ti_cpsw_new-y := cpsw_switchdev.o cpsw_new.o` define classic and switchdev CPSW composites.
- `ti-am65-cpsw-nuss-y := am65-cpsw-nuss.o am65-cpsw-ethtool.o` links AM65 CPSW core with its ethtool operations.
- `ti-am65-cpsw-nuss-$(CONFIG_TI_AM65_CPSW_QOS) += am65-cpsw-qos.o` and `ti-am65-cpsw-nuss-$(CONFIG_TI_K3_AM65_CPSW_SWITCHDEV) += am65-cpsw-switchdev.o` conditionally add optional AM65 features.
- `keystone_netcp-y`, `keystone_netcp_ethss-y`, `icssg-prueth-y`, `icssg-prueth-sr1-y`, and `icssg-y` define other TI composite modules.

## Control Flow

- Kbuild evaluates each `obj-$(CONFIG_*)` assignment based on the selected Kconfig symbols.
- Shared helper object groups are linked into multiple final modules where listed.
- AM65 CPSW NUSS always includes `am65-cpsw-ethtool.o` when `CONFIG_TI_K3_AM65_CPSW_NUSS` is enabled, while QoS and switchdev sources are included only when their feature symbols are enabled.
- ICSSG support builds both a PRU Ethernet composite and a shared `icssg.o` composite from common classifier, queue, config, stats, and ethtool sources.

## Dependencies

- Consumes symbols defined in `sources/linux/drivers/net/ethernet/ti/Kconfig`.
- Depends on C source files in the same directory and ICSSM/ICSSG subdirectories.
- Depends on Kbuild composite-object behavior for `<name>-y` and `<name>-$(CONFIG_SYMBOL)` lists.

## Integration Points

- Links `am65-cpsw-ethtool.o` into `ti-am65-cpsw-nuss.o`, making `am65_cpsw_ethtool_ops_slave` available to the AM65 CPSW core.
- Reuses CPSW ALE, SL, common, and private objects across classic CPSW, switchdev CPSW, DaVinci EMAC, and Keystone paths.
- Integrates optional feature objects without changing the base module name.

## Risks

- Shared object groups create broad rebuild and regression impact. A change in common CPSW objects can affect several drivers.
- Missing a helper object from a composite list results in link-time unresolved symbols rather than local compile errors.
- Optional AM65 feature objects must match Kconfig conditionals used in the C code. Mismatched conditionals can expose callbacks without implementations or build unused code.
- Composite object names determine module names; renaming them affects packaging and user expectations.

## Test/Build Signals

- Build signal: `CONFIG_TI_K3_AM65_CPSW_NUSS=m` should link `am65-cpsw-nuss.o` and `am65-cpsw-ethtool.o` into `ti-am65-cpsw-nuss.o`.
- Optional build signal: enabling QoS or K3 AM65 CPSW switchdev should add `am65-cpsw-qos.o` or `am65-cpsw-switchdev.o` respectively.
- Link signal: unresolved references to ethtool, QoS, ALE, SL, or ICSSG helpers indicate stale object lists.
- Module signal: generated module names should align with Kconfig help text for user-facing drivers.
