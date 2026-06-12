# Research: sources/linux/drivers/gpu/ipu-v3/ipu-dmfc.c

## Purpose
This file configures the IPUv3 Display Multi FIFO Controller. DMFC allocates FIFO slots and wait-for-EOT behavior for display-related memory channels feeding the display processor or DC.

## Important APIs/Data Structures
- `struct dmfc_channel_data` maps IPU channel numbers to DMFC registers, bit shifts, EOT control bits, and maximum FIFO lines.
- `struct dmfc_channel` stores per-channel slot count, IPU pointer, private DMFC pointer, and immutable channel data.
- `struct ipu_dmfc_priv` stores global DMFC MMIO base, mutex, use count, device/IPU pointers, and channel array.
- Exported APIs include `ipu_dmfc_enable_channel()`, `ipu_dmfc_disable_channel()`, `ipu_dmfc_config_wait4eot()`, `ipu_dmfc_get()`, and `ipu_dmfc_put()`.

## Control Flow
`ipu_dmfc_init()` maps the DMFC register block, initializes channel objects from `dmfcdata[]`, assigns two slots to primary display channels, stores private state in `ipu->dmfc_priv`, and writes default DMFC channel/definition/general registers.

Clients look up a DMFC channel by IPU IDMAC channel with `ipu_dmfc_get()`. Enabling/disabling uses a mutex-protected module use count around `IPU_CONF_DMFC_EN`. `ipu_dmfc_config_wait4eot()` calculates whether the assigned slots cover more than the channel's allowed FIFO lines at the given width and sets or clears the channel-specific EOT bit.

## Dependencies
The file depends on Linux export/types/errno/I/O APIs, `<video/imx-ipu-v3.h>`, and `ipu-prv.h`. It uses `ipu_module_enable()` and `ipu_module_disable()` from the common core.

## Integration Points
DMFC is part of display scanout for channels such as `IPUV3_CHANNEL_MEM_BG_SYNC`, `IPUV3_CHANNEL_MEM_FG_SYNC`, and `IPUV3_CHANNEL_MEM_DC_SYNC`. It must be configured consistently with DC, DP, DI, CPMEM stride/burst settings, and the active display width.

## Risks
- The channel table includes numeric channel IDs 24 and 29 without symbolic names in this file, so table edits are error-prone.
- `ipu_dmfc_config_wait4eot()` divides by `width`; callers must not pass zero.
- Module use counts are clamped after underflow, masking unbalanced disable calls.
- `ipu_dmfc_put()` and exit are no-ops, so there is no ownership tracking beyond static channel lookup.

## Test/Build Signals
Build coverage is through the aggregate IPUv3 driver. Runtime signals include successful display scanout without FIFO underruns, correct wait-for-EOT behavior across widths, and module enable reference count matching display channel lifetime.
