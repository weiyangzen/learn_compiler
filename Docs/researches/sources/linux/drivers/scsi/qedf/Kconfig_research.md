# Research: sources/linux/drivers/scsi/qedf/Kconfig

## Purpose
This Kconfig fragment declares the `QEDF` tristate option for the QLogic QEDF FCoE initiator driver. It controls whether the FastLinQ 41000-series FCoE offload driver is disabled, built in, or built as a module.

## Important APIs/Data Structures
- `config QEDF` is the only symbol declared.
- The prompt is `QLogic QEDF 25/40/100Gb FCoE Initiator Driver Support`.
- Dependencies require `PCI`, `SCSI`, `QED`, `LIBFC`, and `LIBFCOE`.
- Selected symbols are `QED_LL2` and `QED_FCOE`.

## Control Flow
There is no runtime control flow. In configuration flow, `QEDF` is visible only when the dependency symbols are enabled. Selecting `QEDF` causes the build system to compile the QEDF objects listed in the sibling Makefile and ensures required QED low-level/FCoE support is selected.

## Dependencies
- PCI device support and the SCSI mid-layer must be present.
- The QED core driver is required.
- libfc and libfcoe are required for Fibre Channel over Ethernet protocol support.
- QED LL2 and FCoE support are selected as lower-level hardware/offload dependencies.

## Integration Points
- The sibling `Makefile` uses `obj-$(CONFIG_QEDF)` to build `qedf.o`.
- QEDF source files integrate with QED, libfc/libfcoe, and the SCSI initiator stack, although this Kconfig file only declares the configuration gate.

## Risks
- Missing dependencies hide the option or prevent the driver from building.
- Selecting lower-level QED features from here couples QEDF availability to the QED driver's internal option layout.
- The indentation of two dependency lines uses spaces rather than tabs, which is tolerated by Kconfig but visually inconsistent.

## Test/Build Signals
- Configuration tests should verify `CONFIG_QEDF=m` and `CONFIG_QEDF=y` paths with dependencies enabled.
- Build success should produce the aggregate `qedf` driver object from the sibling Makefile and include the firmware helper files in this research group.
