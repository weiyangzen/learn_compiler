# Research: sources/linux/drivers/media/pci/intel/ipu6/ipu6-isys-mcd-phy.c

## Purpose
This file implements MCD D-PHY setup for IPU6 ISYS variants with shared multi-lane PHY blocks. It programs large static PHY register sequences based on connected sensor ports and lane counts, manages PHY power/reset/ready handshakes, and reference-counts shared PHY power.

## Important APIs/data structures
The public API is `ipu6_isys_mcd_phy_set_power()`. Static `struct phy_reg` arrays define common initialization and per-port/per-lane register programming for x1, x2, and x4 configurations. Helper tables group these arrays by lane mode. Runtime helpers handle power-up acknowledgment, power-down acknowledgment, reset assertion, ready polling, common init over bound sensors, driver-port to PHY-port mapping, and per-sensor PHY configuration.

## Control flow
On first power-up for a PHY, the function enables power and waits for `POWER_ACK`, deasserts reset, writes common init registers for all sensors bound in the ISYS notifier, writes port/lane-specific register sequences after mapping driver port to PHY port, asserts reset, waits for `READY`, then sets the reference count. Additional users of the same PHY increment the refcount and skip reconfiguration. Power-down decrements the refcount and only disables PHY power when the last user releases it.

## Dependencies
It depends on Linux bits, container/list/refcount, device logging, iopoll, V4L2 async notifier structures, local IPU6 bus, IPU6 device, ISYS, CSI2 header, and platform CSI2 registers.

## Integration points
`ipu6-isys-csi2.c` calls this via `isys->phy_set_power`. The configuration pass walks `isys->notifier.done_list`, so it integrates with sensor async binding and programs the PHY for all currently bound CSI2 sensors, not just the caller.

## Risks
The static register tables are hardware-specific and difficult to validate by inspection. `config_regs[cfg.nlanes / 2]` depends on lane counts being exactly 1, 2, or 4 after prior validation. Shared static `phy_power_ref_count` is global to the module; multi-device scenarios would need scrutiny. If notifier state changes while powered, common init/config sequencing may not reflect newly bound sensors.

## Test/build signals
Build signals include successful compilation with MCD CSI2 register macros and V4L2 async types. Runtime signals include PHY power/ready acknowledgments, successful streaming for x1/x2/x4 supported ports, and correct refcounted power-down when multiple ports share a PHY.
