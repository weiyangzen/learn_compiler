# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/psp_v12_0.c

## Purpose
`psp_v12_0.c` implements PSP v12 callbacks for Renoir and Green Sardine class APUs. It handles ASD/TA firmware init, sysdrv/SOS bootloader loading, ring lifecycle, mode1 reset, and ring write-pointer access.

## Important APIs/Data Structures
The exported API is `psp_v12_0_set_psp_funcs`; `psp_v12_0_funcs` provides `.init_microcode`, `.bootloader_load_sysdrv`, `.bootloader_load_sos`, ring callbacks, `.mode1_reset`, `.ring_get_wptr`, and `.ring_set_wptr`. It operates on `struct psp_context`, `struct psp_ring`, firmware descriptors in `psp->sys` and `psp->sos`, and MP0 C2PMSG registers.

## Control Flow
Microcode init loads ASD and TA firmware, then disables secure display when the APU flags do not identify Renoir. Bootloader sysdrv and SOS paths check C2PMSG_81 sign-of-life, wait for bootloader readiness on C2PMSG_35, copy firmware into PSP memory, write the shifted PSP firmware address to C2PMSG_36, issue command `1 << 16` or `2 << 16`, and wait for completion or sign-of-life change. Ring create writes address, size, and ring type to host mailboxes and waits for response. Ring stop branches for VF vs host mailbox command routing. Mode1 reset waits for PSP ready, sends `GFX_CTRL_CMD_ID_MODE1_RST`, sleeps, then waits on C2PMSG_33.

## Dependencies
The file includes Linux firmware/module support, AMDGPU PSP/ucode/SOC15 headers, MP v12 register headers, GC/SDMA/NBIO offsets, and uses `psp_wait_for`, `psp_copy_fw`, `psp_init_asd_microcode`, `psp_init_ta_microcode`, `amdgpu_sriov_vf`, and SOC15 register macros.

## Integration Points
It is installed into common PSP code through `psp->funcs`. It integrates with firmware loading, APU feature flags, SR-IOV ring handling, reset flows, and ring-buffer memory management.

## Risks
Bootloader commands are expressed as raw shifted values instead of named `PSP_BL__*` constants in the sysdrv/SOS functions, increasing ABI fragility. Secure display support is gated by APU flags and can be silently disabled by clearing the firmware descriptor size. Mode1 reset depends on mailbox response timing after a fixed 500 ms sleep.

## Test/Build Signals
Build signals are successful compile against MP v12 register definitions and firmware declarations. Runtime signals include ASD/TA firmware load, sysdrv/SOS sign-of-life, PSP ring response bits, and mode1 reset success logs.
