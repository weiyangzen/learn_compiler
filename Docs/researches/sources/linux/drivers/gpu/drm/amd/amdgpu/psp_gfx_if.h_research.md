# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/psp_gfx_if.h

## Purpose
`psp_gfx_if.h` defines the command and response ABI between the graphics driver and the Platform Security Processor TEE graphics interface. It covers both mailbox control commands and ring-buffer GPCOM/RBI command frames.

## Important APIs/Data Structures
Important constants include `PSP_GFX_CMD_BUF_VERSION`, command/response masks, `C2PMSG_CMD_GFX_USB_PD_FW_VER`, `GFX_FLAG_RESPONSE`, and `PSP_ERR_UNKNOWN_COMMAND`. The register command enum `psp_gfx_crtl_cmd_id` defines ring initialization, destruction, interrupt control, mode1 reset, IH routing, and VF consume commands. Ring command IDs in `psp_gfx_cmd_id` cover TA load/unload/invoke, ASD, TMR/VMR setup, IP firmware load/save/restore, TOC load, boot config, SR-IOV partitioning, perfmon, NPS mode, and firmware reservation queries. The core structures are `psp_gfx_ctrl`, `psp_gfx_cmd_resp`, `psp_gfx_resp`, `psp_gfx_rb_frame`, `psp_gfx_buf_list`, and `union psp_gfx_commands`.

## Control Flow
There is no executable code. Control flow is represented as an ABI sequence: the driver fills a command buffer, places a `psp_gfx_rb_frame` in a PSP ring, updates the ring write pointer, and waits for PSP to set completion status and response fields.

## Dependencies
The file uses fixed-width integer types and is included by PSP implementation files and common PSP code. Its enum values are consumed by version-specific PSP mailbox code such as ring create/stop, mode reset, firmware loading, and register programming.

## Integration Points
The ABI integrates AMDGPU firmware management, trusted applications, secure display, RAS, SR-IOV, memory partitioning, USB-C PD firmware operations, and firmware attestation with PSP firmware. `enum psp_gfx_fw_type` is the common translation target when driver ucode IDs are converted into PSP firmware categories.

## Risks
Structure layout, field sizes, and alignment are firmware-visible. Any padding, enum, or field-order change can break PSP command parsing. The comment explicitly states physical addresses are GPU virtual addresses, so misuse of CPU physical or DMA addresses is a high-risk integration bug. The firmware type enum has grown over generations; unmapped new ucode IDs will fail firmware loading.

## Test/Build Signals
Build signals are compile failures in PSP and firmware loading paths if structure or enum names change. Runtime signals include PSP command timeouts, nonzero command status, failed TA/session creation, missing firmware load acknowledgements, and ring initialization failures.
