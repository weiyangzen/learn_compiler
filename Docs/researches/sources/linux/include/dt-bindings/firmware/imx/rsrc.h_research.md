# Research: sources/linux/include/dt-bindings/firmware/imx/rsrc.h

## Purpose
Defines i.MX System Controller resource, pad, and control IDs for firmware-mediated device-tree bindings. It lets DTS and firmware clients refer to SCU-managed resources symbolically.

## Important APIs/Data Structures
The file exports large `IMX_SC_R_*` resource IDs for APs, IRQ steering, display, USB, PCIe, DMA, GPU, VPU, peripherals, pads and miscellaneous blocks; `IMX_SC_P_*` pad IDs; and `IMX_SC_C_*` control IDs such as wake, low-power, clock, calibration, interface-select, delay, and miscellaneous controls.

## Control Flow
No code executes. Device-tree or firmware-facing consumers compile these constants into cells or API arguments; the i.MX SCU firmware interface uses the numeric ID to address a resource, pad, or control.

## Dependencies
No includes. It depends on the NXP/Freescale SCU firmware ABI keeping resource/control numbering stable.

## Integration Points
Used by i.MX platforms where clocks, power, pin/pad, and device access are managed through System Controller firmware. It is a shared vocabulary between DT descriptions, Linux SCU clients, and firmware.

## Risks
This is a broad firmware ABI surface; renumbering any ID breaks DTBs and firmware calls. Similar names for instances and subresources make copy/paste mistakes likely. Resource, pad, and control spaces are separate and must not be mixed.

## Test/Build Signals
Build signals are DTS/C preprocessing success. Runtime signals are successful SCU resource lookup/control calls and firmware errors when a DT node uses an invalid or unauthorized ID.
