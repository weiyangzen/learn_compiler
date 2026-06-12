# Research: sources/linux/drivers/net/ethernet/apm/xgene/xgene_enet_cle.h

## Purpose
- This header defines the X-Gene classifier/preclassifier register map, packed field positions, parser/tree enums, RSS constants, and software structures used to build classifier hardware tables.
- It declares the classifier ops table consumed by the main driver.

## Important APIs/Data Structures
- Enums describe packet-tree nodes, byte-store modes, node types, operations, parser selection, classifier DRAM types, command types, RSS hash type, protocol type/version, and default DB pointer indexes.
- Key structures are `xgene_cle_ptree_branch`, `xgene_cle_ptree_ewdn`, `xgene_cle_ptree_key`, `xgene_cle_ptree_kn`, `xgene_cle_dbptr`, `xgene_cle_ptree`, and `xgene_enet_cle`.
- Exports `const struct xgene_cle_ops xgene_cle3in_ops`.

## Control Flow
- The header is declarative; `xgene_enet_cle.c` uses these structures to convert software packet-tree and DB-pointer state into hardware writes.
- Main initialization fills high-level `xgene_enet_cle` fields before calling the ops table declared here.

## Dependencies
- Includes Linux IO and random headers.
- Depends on `struct xgene_cle_ops` being defined by `xgene_enet_main.h` before use in normal include order.

## Integration Points
- Included by `xgene_enet_main.h`, making classifier state part of `struct xgene_enet_pdata`.
- Provides the data contract between main XGMII initialization and classifier hardware programming.

## Risks
- Packed bit positions are hardware ABI; errors break parser tree traversal, RSS, or destination queue selection.
- The header includes implementation-oriented details directly in shared private state, increasing coupling between classifier and main driver.

## Test/Build Signals
- Build signal is successful compilation of `xgene_enet_cle.c` and main driver code against these structures.
- Runtime signal is correct RSS/classifier programming during XGMII probe.
