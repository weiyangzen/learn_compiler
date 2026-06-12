# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/pcie_vdec0_brdg_ctrl_axuser_msix_vcd_regs.h

## Purpose
This header defines AXUSER policy registers for the VCD MSI-X path in the PCIe video-decoder bridge. It tunes the transaction attributes attached to VCD-originated MSI-X signaling.

## Important APIs/Data Structures
The interface again follows the 19-register AXUSER template: high-bandwidth metadata and override words plus local-bus coordination, lock, reserved, and override fields. The path-specific distinction is the `MSIX_VCD` prefix.

## Control Flow
The driver programs these registers during bridge and interrupt-path setup. After configuration, any VCD MSI-X traffic emitted through the bridge uses the selected AXUSER and local-bus attributes.

## Dependencies
This file depends on the surrounding bridge control block for actual MSI-X cause generation and masking, and on the host-side PCIe/MSI-X infrastructure for delivery. It is one of the path-specific policy blocks included by `gaudi2_regs.h`.

## Integration Points
VCD interrupt enablement and performance tuning integrate here, especially when the platform differentiates between transaction attributes for VCD versus other bridge-generated interrupts.

## Risks
The same AXUSER hazards apply here as in the sibling headers, but on a path likely associated with decoder/video-completion signaling. A bad configuration can make interrupt failure look like a decode pipeline problem instead of an interconnect policy mistake.

## Test/Build Signals
There is no direct executable signal in the file. Runtime validation would be successful VCD MSI-X interrupt delivery and clean bridge behavior while VCD events are generated.
