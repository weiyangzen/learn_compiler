# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/psp_v14_0.c

## Purpose
`psp_v14_0.c` implements PSP v14 callbacks for MP0 14.0.2, 14.0.3, and 14.0.5. It handles microcode init, bootloader component loading, ring lifecycle, memory training, USB-C PD firmware load/read, and SPI ROM update/status.

## Important APIs/Data Structures
The exported API is `psp_v14_0_set_psp_funcs`. The callback table includes firmware init, component loads for KDB/SPL/SYSDRV/SOC/INTF/DBG-as-HAD/RAS/IPKEYMGR/SOS, ring create/stop/destroy, ring write-pointer access, memory training, USB-C PD load/read, SPI ROM update, and VBIOS flash status. It uses `struct psp_context`, `struct psp_bin_desc`, `struct psp_memory_training_context`, `struct psp_ring`, and MPASP C2PMSG registers.

## Control Flow
Microcode init loads SOS+TA for 14.0.2/14.0.3 and TOC+TA for 14.0.5. Bootloader components are loaded only if SOS is not already alive; the code waits for bootloader readiness, clears and fills the 1 MB PSP buffer, publishes its address, sends the command, and waits for completion. Ring management branches between SR-IOV VF C2PMSG_101-103 and PF C2PMSG_64/67/69-71. Memory training follows the v13-style signature-driven save/restore/long/short flow and protects the bottom visible VRAM range during long training. USB-C PD loading shifts the LFB address by 20 and polls up to 240 seconds. SPI update writes low/high image address through C2PMSG_116 and command mailbox C2PMSG_115, then flashes the image.

## Dependencies
The file includes DRM device-enter helpers, `vmalloc`, AMDGPU PSP/ucode/SOC15 headers, `psp_v14_0.h`, and MP 14.0.2 register offsets/masks. It depends on common PSP wait/copy/init helpers, `amdgpu_device_vram_access`, `amdgpu_device_flush_hdp`, and SOC15 register macros.

## Integration Points
It plugs into common PSP code through `psp->funcs`. It integrates with firmware packaging via `MODULE_FIRMWARE`, reset/resume memory training, SR-IOV mailbox communication, USB-C PD firmware servicing, and VBIOS flashing.

## Risks
`psp_v14_0_exec_spi_cmd` computes a special long wait for flash-image update, then immediately performs a second normal `psp_wait_for` and overwrites `ret`; this should be checked against intended timeout behavior. Bootloader command naming differs for debug driver because PSP v14 renamed it to HAD. Memory training and SPI flashing have high failure impact due to VRAM preservation and firmware update semantics.

## Test/Build Signals
Build signals include MPASP register header compatibility and firmware declarations. Runtime signals include bootloader ready responses, ring creation acknowledgements, memory training success logs, USB-C PD firmware status/version, and nonzero SPI mailbox status during VBIOS flash failures.
