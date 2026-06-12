# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/pcie_vdec0_brdg_ctrl_axuser_msix_l2c_regs.h

## Purpose
This header provides AXUSER policy registers for the L2C MSI-X channel of the PCIe video-decoder bridge. It lets software assign transaction attributes specifically to MSI-X traffic associated with the L2C path.

## Important APIs/Data Structures
The register set matches the shared AXUSER template: high-bandwidth ASID/MMU/order/no-snoop/QoS/core fields, read/write override words, plus local-bus coordination and override fields. The path identity is encoded in the macro prefix `MSIX_L2C`.

## Control Flow
The implied flow is static configuration during bridge bring-up. Software writes the AXUSER policy once, and later L2C MSI-X traffic inherits that metadata as it traverses the bridge.

## Dependencies
This file is tightly coupled with the other `pcie_vdec0_brdg_ctrl_axuser_*` headers and with the main bridge registers that enable, mask, and diagnose MSI-X signaling. It is not useful in isolation.

## Integration Points
Any code separating L2C interrupt handling from other bridge interrupts can use this block to preserve proper access attributes for that channel. It matters most when the interconnect enforces translation or coherency based on AXUSER state.

## Risks
Even though the block is small, the policy it carries is high impact. Incorrect ASID, bypass, or ordering on the L2C MSI-X path can create delivery failures that look like missing interrupts rather than obvious protection faults.

## Test/Build Signals
Build-time confidence is limited to macro presence. Runtime confidence would come from successful L2C MSI-X writes and clean bridge operation under conditions that exercise the L2C interrupt channel.
