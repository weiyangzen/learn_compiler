# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/psp_v3_1.c

## Purpose
`psp_v3_1.c` implements PSP callbacks for older Vega-class MP0 v3.1 hardware. It handles SOS/ASD firmware init, sysdrv/SOS bootloader loading, IH rerouting, ring lifecycle, SMU reload quirk detection, mode1 reset, and ring write-pointer access.

## Important APIs/Data Structures
The exported API is `psp_v3_1_set_psp_funcs`. The function table provides firmware init, sysdrv/SOS bootloader loads, ring create/stop/destroy, SMU reload quirk, mode1 reset, and ring write-pointer callbacks. It uses `struct psp_context`, `struct psp_ring`, `struct amdgpu_device`, MP0 C2PMSG registers, and IH client register fields.

## Control Flow
Microcode init loads SOS then ASD firmware. Sysdrv and SOS bootloader flows check C2PMSG_81 sign-of-life, wait on C2PMSG_35, copy firmware with `psp_copy_fw`, publish the shifted firmware address through C2PMSG_36, issue the bootloader command, delay, and wait. Before ring creation, `psp_v3_1_reroute_ih` programs VMC and UMC IH routing through PSP mailbox commands. Ring creation branches between SR-IOV C2PMSG_101-103 and host C2PMSG_64/69/70/71. Mode1 reset waits for PSP readiness, sends `GFX_CTRL_CMD_ID_MODE1_RST`, sleeps, and waits on C2PMSG_33.

## Dependencies
The file depends on Linux firmware/module/PCI headers, AMDGPU PSP/ucode/SOC15 headers, MP/GC/SDMA/NBIO/OSS register headers, and shared helpers such as `psp_wait_for`, `psp_copy_fw`, `psp_init_sos_microcode`, `psp_init_asd_microcode`, `amdgpu_bo_free_kernel`, and `amdgpu_sriov_vf`.

## Integration Points
It integrates with common PSP setup through `psp->funcs`, firmware packaging for Vega10/Vega12 blobs, SR-IOV ring paths, reset flows, SMU reload decisions, and interrupt routing for VMC/UMC through PSP-mediated GBR IH setup.

## Risks
IH rerouting ignores return values from `psp_wait_for`, so failures may surface later as missing interrupts. The SMU reload quirk reads a hard-coded MP1 firmware flags address through PCIe. VF paths maintain `ring_wptr` in software while PF paths use C2PMSG_67. Older mailbox masks differ from newer named constants, making cross-version changes risky.

## Test/Build Signals
Build signals include register-field compatibility and firmware declarations. Runtime signals include successful SOS/ASD load, bootloader sign-of-life, IH rerouting effects, PSP ring command processing, mode1 reset success logs, and correct SMU reload quirk decisions.
