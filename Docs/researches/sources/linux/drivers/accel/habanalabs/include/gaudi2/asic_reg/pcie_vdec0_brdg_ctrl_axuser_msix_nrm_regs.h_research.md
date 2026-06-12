# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/pcie_vdec0_brdg_ctrl_axuser_msix_nrm_regs.h

## Purpose
This header defines AXUSER controls for the normal MSI-X path of the PCIe video-decoder bridge. It is the policy block for the routine, non-abnormal interrupt flow.

## Important APIs/Data Structures
The file exports the same fixed AXUSER policy surface as its siblings: high-bandwidth metadata fields, override words, and local-bus coordination/override registers. The semantic focus is `MSIX_NRM`, the normal interrupt channel.

## Control Flow
Program the normal MSI-X path attributes before enabling or using that interrupt route, then rely on the bridge to stamp those attributes onto future MSI-X writes. There is no local handshake or status register in this header.

## Dependencies
This header works with the main bridge control registers and with the `pcie_wrap`/DBI/AUX infrastructure that ultimately delivers MSI-X to the host. It is one member of a uniform AXUSER family.

## Integration Points
Normal MSI-X configuration paths integrate here. The header is relevant when the driver needs predictable AXI tagging for standard decoder-related interrupts and wants that path distinguished from abnormal, VCD, or L2C routes.

## Risks
Configuration errors here can silently break normal interrupt delivery. Because the path is expected to be exercised frequently, bad AXUSER policy could manifest as intermittent or load-dependent interrupt loss, which is difficult to debug from higher layers.

## Test/Build Signals
Compile-time signal is limited to successful inclusion. Runtime validation would come from reliable normal MSI-X interrupt delivery and the absence of bridge-side access violations when the normal path is active.
