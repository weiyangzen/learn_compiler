# Research: sources/linux/fs/quota/Kconfig

## Purpose
This Kconfig file defines quota subsystem options, quota warning interfaces, debugging, generic quota tree support, quota format support, and the internal quotactl selector.

## Important APIs/Data Structures
Key symbols are `QUOTA`, `QUOTA_NETLINK_INTERFACE`, `PRINT_QUOTA_WARNING`, `QUOTA_DEBUG`, `QUOTA_TREE`, `QFMT_V1`, `QFMT_V2`, and `QUOTACTL`. `QUOTA` selects `QUOTACTL`; `QFMT_V2` selects `QUOTA_TREE`.

## Control Flow
Enabling `QUOTA` makes quota support available and enables quotactl infrastructure. `QUOTA_NETLINK_INTERFACE` adds netlink warning reporting when `QUOTACTL` and `NET` are available. `PRINT_QUOTA_WARNING` is marked obsolete and depends on `BROKEN`. Format symbols select old v1 or vfsv0/vfsv1 support, with v2 pulling in tree-structured quota support.

## Dependencies
Dependencies include `NET` for netlink warning reporting, `QUOTA` for format/debug options, and internal `QUOTACTL` selection. The options map directly to object selections in the quota Makefile.

## Integration Points
The Makefile builds `dquot.o`, format handlers, tree support, quotactl/kqid support, and netlink support based on these symbols. Filesystems that support quotas depend on these options being enabled elsewhere.

## Risks
Because `QUOTACTL` is bool and default `n`, it must be selected by `QUOTA`; enabling format modules without core quota support is prevented by dependencies. The obsolete console warning option is intentionally unavailable unless `BROKEN`.

## Test/Build Signals
Configuration tests should verify `QUOTA=y` selects `QUOTACTL`, `QFMT_V2` selects `QUOTA_TREE`, and netlink quota warnings appear only when net support is present.
