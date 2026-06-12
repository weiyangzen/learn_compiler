# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/disp.c

## Purpose
`disp.c` implements the R535 RM-backed display engine adapter. It maps Nouveau display channels, heads, connectors, outputs, DP/HDMI/HDA/backlight operations, AUX, HPD/IRQ events, and display discovery onto RM allocation/control calls.

## Important APIs/Data Structures
It defines display channel function tables for core, window, immediate, and cursor channels; IOR function tables for SOR HDMI/DP/HDA/backlight; head and output function tables; event handlers; and `r535_disp` as `nvkm_rm_api_disp`. Key functions include `r535_disp_chan_set_pushbuf`, `r535_dmac_alloc/init/push/bind`, `r535_bl_ctrl`, DP/HDMI audio/link helpers, `r535_outp_new`, `r535_dp_aux_xfer`, `r535_disp_oneinit`, `r535_disp_init`, and `r535_disp_intr`.

## Control Flow
Channel setup records user pushbuffer memory, informs RM about the pushbuffer, and allocates the RM display channel. Output discovery queries RM/BIOs-backed display IDs, creates connectors and outputs, and maps RM display IDs back to Nouveau objects. Link and audio operations issue specific RM control commands. Init registers RM events and enables display interrupt handling; IRQ/HPD callbacks translate RM event payloads into Nouveau display events.

## Dependencies
It depends on NVKM display internals, RAMHT, BIOS connector data, GSP, MMU/VFN, RM GPU metadata, generated R535 display headers, Linux ACPI, and common RM allocation/control/event APIs.

## Integration Points
It is the R535 display implementation consumed by GSP-RM device setup. It connects kernel modesetting-facing Nouveau display objects to firmware-managed display resources.

## Risks
The file translates many object models: RM display IDs, BIOS connectors, Nouveau heads/IORs/outps, and channel classes. A mismatch can break detection, AUX, MST VCPI, audio, backlight, or interrupt delivery. Several paths use `WARN_ON` for RM control failures, so runtime diagnostics are important.

## Test/Build Signals
Runtime signals include successful display oneinit/static-info queries, connector/output enumeration, DP AUX transfers, HPD/IRQ events, channel allocation, and working HDMI/DP audio/backlight controls.
