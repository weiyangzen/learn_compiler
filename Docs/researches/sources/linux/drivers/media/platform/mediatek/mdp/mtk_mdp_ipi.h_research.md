# Research: sources/linux/drivers/media/platform/mediatek/mdp/mtk_mdp_ipi.h

## Purpose
Defines the packed inter-processor interface between the AP-side legacy MDP driver and the MediaTek VPU firmware.

## Important APIs/Data Structures
Defines message IDs for init/deinit/process and acknowledgements, `struct mdp_ipi_init`, `struct mdp_ipi_comm`, `struct mdp_ipi_comm_ack`, image configuration structs, buffer descriptors, misc controls, and `struct mdp_process_vsi`.

## Control Flow
No executable flow exists. The expected message flow is AP init creates a VPU instance and shared VSI mapping, AP process sends current `mdp_process_vsi`, and AP deinit tears the instance down.

## Dependencies
Uses fixed-width integer types and four-byte packing to match firmware layout.

## Integration Points
Included by `mtk_mdp_vpu.h` and filled by `mtk_mdp_regs.c` before `mtk_mdp_vpu_process` sends the process command.

## Risks
This is a firmware ABI. Packing, field size, message ID, or plane-count changes must be coordinated with VPU firmware. `ap_inst` stores a kernel pointer as a 64-bit integer.

## Test/Build Signals
Runtime signals are successful `VPU_MDP_INIT_ACK`, nonzero mapped `vsi`, process acknowledgements with zero status, and correct output for all supported plane counts.
