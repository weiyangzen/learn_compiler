# Research: sources/linux/drivers/scsi/cxgbi/Kconfig

## Purpose
This Kconfig file is the top-level configuration aggregator for Chelsio iSCSI offload (`cxgbi`) SCSI drivers. It does not define options directly; it includes the T3 and T4 subdriver Kconfig files.

## Important APIs/Data Structures
- Sources `drivers/scsi/cxgbi/cxgb3i/Kconfig`.
- Sources `drivers/scsi/cxgbi/cxgb4i/Kconfig`.
- Uses SPDX license marker `GPL-2.0-only`.

## Control Flow
Kconfig processing enters this file from a higher SCSI menu and then evaluates the sourced submenus/options in order. The actual tristate symbols and dependency/select logic live in the subdriver Kconfig files.

## Dependencies
- Relies on the relative kernel source paths for `cxgb3i` and `cxgb4i` Kconfig files.
- Depends on the parent SCSI Kconfig to include this file in the appropriate menu context.

## Integration Points
- Connects the shared `cxgbi` directory to kernel configuration.
- Enables both listed subdrivers to participate in the same parent SCSI/iSCSI configuration area.

## Risks
- If either sourced file path changes, Kconfig evaluation fails or silently loses an available subdriver depending on tooling.
- Because this file has no wrapping menu or shared symbol, shared dependency policy must be repeated in each subdriver Kconfig.

## Test/Build Signals
- `make menuconfig` or `make oldconfig` should show both Chelsio T3 and T4 iSCSI options when their dependencies are satisfiable.
- Kconfig parser validation should succeed with no missing source-file diagnostics.
