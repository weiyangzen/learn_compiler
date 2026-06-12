# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/psp_v10_0.c

## Purpose
`psp_v10_0.c` implements PSP function callbacks for MP0 v10-era APUs such as Raven, Picasso, and Raven2. It covers ASD/TA firmware discovery, PSP ring creation/destruction, write-pointer access, and an unsupported mode1 reset hook.

## Important APIs/Data Structures
The exported integration API is `psp_v10_0_set_psp_funcs`, which installs `psp_v10_0_funcs` into `struct psp_context`. The function table provides `.init_microcode`, `.ring_create`, `.ring_stop`, `.ring_destroy`, `.mode1_reset`, `.ring_get_wptr`, and `.ring_set_wptr`. The code uses `struct psp_context`, `struct psp_ring`, `struct amdgpu_device`, and mailbox registers `mmMP0_SMN_C2PMSG_64`, `_67`, `_69`, `_70`, and `_71`.

## Control Flow
Initialization decodes an MP0 firmware prefix, loads ASD firmware, then loads TA firmware. A Raven A1 secure-display firmware version quirk clears secure display size. Ring creation writes ring low address, high address, size, and ring type into PSP mailboxes, waits after the write, then polls for `MBOX_TOS_RESP_FLAG`. Ring stop sends destroy command `3 << 16`, waits, and polls the response flag. Ring destroy stops the ring and frees `adev->firmware.rbuf`.

## Dependencies
The file depends on `amdgpu.h`, `amdgpu_psp.h`, `amdgpu_ucode.h`, `soc15_common.h`, `psp_v10_0.h`, and register offset headers for MP, GC, and SDMA. Firmware dependencies are declared through `MODULE_FIRMWARE` for Raven/Picasso ASD and TA blobs.

## Integration Points
It plugs into common PSP code through `struct psp_funcs`. Firmware loading uses `psp_init_asd_microcode`, `psp_init_ta_microcode`, and `amdgpu_ucode_ip_version_decode`. Mailbox synchronization uses `psp_wait_for`; ring buffer memory ownership uses `amdgpu_bo_free_kernel`.

## Risks
The create/stop path relies on fixed mailbox semantics and a hard-coded `mdelay(20)` for handshake timing. Mode1 reset always returns `-EINVAL`, so higher-level reset paths must tolerate lack of support. Secure display is conditionally disabled based on a narrow GC version, PCI revision, and firmware version combination.

## Test/Build Signals
Build signals include firmware declaration coverage and successful compilation against MP0 v10 register headers. Runtime signals are PSP ring creation success, ASD/TA firmware load success, secure display behavior on Raven A1, and expected `-EINVAL` from mode1 reset attempts.
