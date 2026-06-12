# Research: sources/linux/drivers/scsi/cxgbi/cxgb4i/Kbuild

## Purpose
This Kbuild file defines compilation inputs for the Chelsio T4 iSCSI offload driver object. It adds T4-specific and shared Chelsio include paths and builds `cxgb4i.o` when the T4 iSCSI option is enabled.

## Important APIs/Data Structures
- Adds `drivers/net/ethernet/chelsio/cxgb4` to `ccflags-y`.
- Adds `drivers/net/ethernet/chelsio/libcxgb` to `ccflags-y`.
- `obj-$(CONFIG_SCSI_CXGB4_ISCSI) += cxgb4i.o`.

## Control Flow
Kbuild processes this file when the parent `cxgbi` Makefile descends into the T4 subdirectory. The T4-specific source is compiled only when `CONFIG_SCSI_CXGB4_ISCSI` is enabled as built-in or module.

## Dependencies
- Depends on the T4 Ethernet driver headers and shared Chelsio library headers.
- Depends on the parent `cxgbi` Makefile to also include `libcxgbi.o`.
- Depends on `cxgb4i.c` existing in the same directory, although that source is outside this work item.

## Integration Points
- Supplies include paths for the T4 iSCSI offload source.
- Connects the Kconfig symbol to the actual object file built for the T4 hardware-generation implementation.

## Risks
- The file is minimal, so missing lower-level dependencies must be caught by `cxgb4i/Kconfig` or compilation errors.
- Header basename overlap between `cxgb4` and shared Chelsio include directories could be sensitive to include order.

## Test/Build Signals
- With `CONFIG_SCSI_CXGB4_ISCSI=m`, Kbuild should compile `cxgb4i.o` and link it with shared `libcxgbi.o`.
- Include path regressions appear as missing T4 Chelsio header or type errors during `cxgb4i.o` compilation.
