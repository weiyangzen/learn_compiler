# Research: sources/linux/drivers/net/ethernet/hisilicon/hns3/Makefile

## Purpose
The HNS3 `Makefile` defines how the newer Hisilicon HNS3 Ethernet framework, netdev client, PF driver, VF driver, DCB support, and shared common objects are built from Kconfig selections.

## Important APIs/Data Structures
The build targets are `hnae3.o` for `CONFIG_HNS3`, `hns3.o` for `CONFIG_HNS3_ENET`, `hclgevf.o` plus `hclge-common.o` for `CONFIG_HNS3_HCLGEVF`, and `hclge.o` plus `hclge-common.o` for `CONFIG_HNS3_HCLGE`. Object lists include netdev files, ethtool/debugfs files, VF main/mailbox/devlink/register files, PF main/MDIO/TM/register/mailbox/error/debugfs/PTP/devlink files, and optional DCB objects.

## Control Flow
As a makefile, it has build-time rather than runtime flow. Kconfig symbols select which modules/objects are compiled. Shared common command/RSS/TQP-stat objects are grouped into `hclge-common-objs` and linked into both PF and VF configurations that request `hclge-common.o`.

## Dependencies
The file sets include paths for the HNS3 root, `hns3pf`, `hns3vf`, and `hns3_common` directories. It depends on kernel build variables such as `obj-*`, `<module>-objs`, and `<module>-$(CONFIG_*)`, plus Kconfig symbols `CONFIG_HNS3`, `CONFIG_HNS3_ENET`, `CONFIG_HNS3_DCB`, `CONFIG_HNS3_HCLGEVF`, and `CONFIG_HNS3_HCLGE`.

## Integration Points
`hnae3.o` provides the HNAE3 framework used by PF/VF algorithms and clients. `hns3.o` is the netdev-facing client module. `hclge.o` and `hclgevf.o` provide PF/VF hardware back ends and share `hclge-common.o`. Optional DCB additions integrate into both the netdev and PF modules when enabled.

## Risks
Object grouping must avoid duplicate symbols when both PF and VF select `hclge-common.o`. Include path order can hide missing explicit includes. The trailing backslash on the `hclge-objs` continuation makes later edits sensitive to whitespace and blank-line handling. Build targets must stay aligned with Kconfig dependencies or modules may link without required common code.

## Test/Build Signals
Primary validation is kernel build coverage across combinations: `CONFIG_HNS3`, `CONFIG_HNS3_ENET`, PF only, VF only, PF+VF, and DCB enabled/disabled. Link-time duplicate or unresolved symbols are the strongest signal for object-list mistakes.
