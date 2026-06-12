# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/psp_v13_0.c

## Purpose
`psp_v13_0.c` is the broad PSP v13 implementation and also covers several MP0 14.0.x TOC-based variants. It handles microcode selection, bootloader sequencing, ring management, memory training, USB-C PD firmware operations, SPI ROM update/dump, RAS capability discovery, auxiliary SOS/reload decisions, fatal-error recovery quirks, and VF no-ring register programming.

## Important APIs/Data Structures
The exported API is `psp_v13_0_set_psp_funcs`. `psp_v13_0_funcs` wires a large `struct psp_funcs` table: firmware init, bootloader wait, component loads for KDB/SPL/SYSDRV/SOC/INTF/DBG/RAS/SPDM/SOS, ring callbacks, memory training, USB-C PD load/read, SPI ROM update/dump/status, fatal error quirk, RAS capability query, auxiliary SOS check, reload-needed check, and register programming without a ring. Important structures are `struct psp_context`, `struct psp_bin_desc`, `struct psp_memory_training_context`, `struct amdgpu_ras`, and `struct amdgpu_device`.

## Control Flow
Microcode init switches on MP0 IP version, choosing SOS+TA or TOC+TA flows and skipping RAS TA on SR-IOV guests for 13.0.2. Bootloader waits use C2PMSG_35 for most chips and a longer VMBX/C2PMSG_33 plus status-print path for 13.0.6, 13.0.12, 13.0.14, and 13.0.15. Component loading checks SOS sign-of-life, clears the 1 MB PSP buffer, copies the descriptor bytes into it, writes the shifted PSP buffer address, issues a bootloader command, and waits. SOS load records the SOS firmware version from C2PMSG_58. Ring create/stop branches between SR-IOV C2PMSG_101-103 and host C2PMSG_64/67/69-71. Memory training computes required save/restore/short/long operations from signatures, protects the bottom of visible VRAM during long training, and exchanges training data with VRAM. SPI commands write C2PMSG_115/116, ring C2PMSG_73, and poll for ready/status.

## Dependencies
The file depends on DRM device-enter helpers, `vmalloc`, AMDGPU PSP/ucode/RAS/SOC15 headers, MP v13 register headers, and common helpers including `psp_wait_for`, `psp_wait_for_spirom_update`, `amdgpu_ras_query_boot_status`, `amdgpu_ras_get_context`, `amdgpu_device_vram_access`, and `amdgpu_device_flush_hdp`.

## Integration Points
The implementation is central to PSP dispatch for multiple ASIC generations. It integrates with firmware packaging through many `MODULE_FIRMWARE` names, RAS through boot status and hardware capability registers, SR-IOV through separate mailbox paths and VF register programming, reset recovery through fatal-error quirk and reload checks, USB-C PD through long-running firmware loading, and VBIOS flashing through SPI ROM callbacks.

## Risks
The IP-version switch uses `BUG()` for unknown versions, making version selection correctness critical. The bootloader wait logic has generation-specific mailbox masks and long polling paths. `psp_v13_0_bootloader_load_spl` passes `&psp->kdb` while issuing `PSP_BL__LOAD_TOS_SPL_TABLE`, which is worth verifying against the firmware contract. SPI update/dump paths are destructive or long-running and depend on `PSP_SPIROM_UPDATE_TIMEOUT`. Memory training touches visible VRAM and must not run with invalid aperture mappings.

## Test/Build Signals
Build signals include firmware declarations, register header availability, and matching `struct psp_funcs` members. Runtime signals include bootloader completion, status prints during long waits, SOS version capture, PSP ring tests, memory training counter increments, USB-C PD command completion, SPI ROM status, RAS capability fields, and reload-needed decisions.
