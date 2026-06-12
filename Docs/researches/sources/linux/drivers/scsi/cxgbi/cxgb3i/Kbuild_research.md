# Research: sources/linux/drivers/scsi/cxgbi/cxgb3i/Kbuild

## Purpose
This Kbuild file defines compilation inputs for the Chelsio T3 iSCSI offload driver object. It adds T3-specific and shared Chelsio include paths and builds `cxgb3i.o` when the T3 iSCSI symbol is enabled.

## Important APIs/Data Structures
- Adds `drivers/net/ethernet/chelsio/cxgb3` to the include path.
- Adds `drivers/net/ethernet/chelsio/libcxgb` to the include path.
- `obj-$(CONFIG_SCSI_CXGB3_ISCSI) += cxgb3i.o`.

## Control Flow
Kbuild reaches this file when the parent `cxgbi` Makefile descends into `cxgb3i/`. It conditionally compiles `cxgb3i.c` into `cxgb3i.o` based on `CONFIG_SCSI_CXGB3_ISCSI`.

## Dependencies
- Depends on the T3 Ethernet driver headers for CPL, offload, adapter, and control definitions.
- Depends on shared Chelsio library headers.
- Depends on the top-level `cxgbi` build to include shared `libcxgbi.o`.

## Integration Points
- Supplies the include paths required by `cxgb3i.c`, especially headers like `common.h`, `t3_cpl.h`, `t3cdev.h`, and `cxgb3_offload.h`.
- Participates in module or built-in linkage selected by the Kconfig tristate.

## Risks
- Missing or reordered include paths can break `cxgb3i.c` because it includes hardware-generation headers by basename.
- This file only builds the hardware-specific object; enabling it without the parent shared library would be incomplete, so parent Makefile coordination is required.

## Test/Build Signals
- With `CONFIG_SCSI_CXGB3_ISCSI=m`, Kbuild should produce a module containing `cxgb3i.o` plus shared `libcxgbi.o`.
- Header-resolution failures here usually indicate changed Chelsio Ethernet paths rather than SCSI code errors.
