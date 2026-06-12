# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/psp_v15_0.c

## Purpose
`psp_v15_0.c` implements PSP callbacks for MP0 15.0.0. It provides TOC/TA firmware initialization and PSP ring lifecycle/write-pointer operations.

## Important APIs/Data Structures
The exported API is `psp_v15_0_0_set_psp_funcs`. The function table supplies `.init_microcode`, `.ring_create`, `.ring_stop`, `.ring_destroy`, `.ring_get_wptr`, and `.ring_set_wptr`. It uses `struct psp_context`, `struct psp_ring`, `struct amdgpu_device`, and MPASP/PCRU1 mailbox registers.

## Control Flow
Firmware init decodes the MP0 ucode prefix and loads TOC then TA firmware. Ring stop branches between VF `regMPASP_SMN_C2PMSG_101` and PF `regMPASP_PCRU1_MPASP_C2PMSG_64`, writes a destroy command, delays, and waits for bit 31. Ring create in VF mode stops first, writes low/high ring address to C2PMSG_102/103, sends GPCOM init, and waits. PF mode waits for SOS ready, writes address and size to PCRU1 MPASP C2PMSG_69/70/71, sends the shifted ring type to C2PMSG_64, and waits. Destroy frees the firmware ring buffer.

## Dependencies
The file depends on DRM/vmalloc includes, AMDGPU PSP/ucode/SOC15 headers, `psp_v15_0.h`, and MP 15.0.0 register offsets/masks. Firmware dependencies are `amdgpu/psp_15_0_0_toc.bin` and `amdgpu/psp_15_0_0_ta.bin`.

## Integration Points
It integrates through the common PSP function table and mailbox ABI. Its use of PCRU1 MPASP registers on PF paths distinguishes it from v14-style MPASP register naming.

## Risks
The callback surface is minimal and does not include bootloader component load, memory training, RAS, USB-C PD, or SPI operations. The VF error log in ring creation names `psp_v14_0_ring_stop_sriov`, which can mislead debugging. Register-name differences between VF and PF paths make copy/paste mistakes likely.

## Test/Build Signals
Build signals include MP 15.0.0 register compatibility and firmware declarations. Runtime signals are successful TOC/TA firmware init and PSP ring create/stop acknowledgements in PF and VF modes.
