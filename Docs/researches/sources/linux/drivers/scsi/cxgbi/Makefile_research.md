# Research: sources/linux/drivers/scsi/cxgbi/Makefile

## Purpose
This Makefile builds the shared Chelsio iSCSI offload library and dispatches into the selected T3/T4 subdriver directories. It also adds the shared Chelsio library include path needed by the local source.

## Important APIs/Data Structures
- Adds `-I $(srctree)/drivers/net/ethernet/chelsio/libcxgb` to `ccflags-y`.
- `obj-$(CONFIG_SCSI_CXGB3_ISCSI)` builds `libcxgbi.o` and descends into `cxgb3i/`.
- `obj-$(CONFIG_SCSI_CXGB4_ISCSI)` builds `libcxgbi.o` and descends into `cxgb4i/`.

## Control Flow
Kbuild evaluates the selected configuration symbols. If either Chelsio iSCSI driver is enabled, it includes the shared `libcxgbi.o`; then it descends into the corresponding hardware-generation subdirectory for the generation-specific object.

## Dependencies
- Depends on Kconfig symbols from `cxgb3i/Kconfig` and `cxgb4i/Kconfig`.
- Depends on shared Chelsio networking headers under `drivers/net/ethernet/chelsio/libcxgb`.
- Depends on `libcxgbi.c` or equivalent local object source existing in this directory.

## Integration Points
- Bridges SCSI iSCSI offload drivers with Chelsio Ethernet support headers.
- Ensures both T3 and T4 variants share the common `libcxgbi` implementation.

## Risks
- If both T3 and T4 are built into the same link unit, repeated `libcxgbi.o` references rely on Kbuild de-duplication; build-system changes could expose duplicate object issues.
- Include path ordering can affect which Chelsio headers are found if names overlap between hardware-generation directories.

## Test/Build Signals
- Enabling `CONFIG_SCSI_CXGB3_ISCSI` should build `libcxgbi.o` and `cxgb3i/cxgb3i.o`.
- Enabling `CONFIG_SCSI_CXGB4_ISCSI` should build `libcxgbi.o` and `cxgb4i/cxgb4i.o`.
- A combined T3/T4 build should not report duplicate symbol definitions from the shared library.
