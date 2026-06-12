# Research: sources/linux/drivers/staging/media/meson/vdec/vdec_hevc.c

## Purpose
This file implements the `amvdec_ops` backend for the Amlogic VDEC_HEVC hardware block. Despite the name, this block is used here for VP9 firmware-backed decode on the platform tables, and the code handles block power sequencing, firmware upload, elementary-stream parser routing, stream FIFO setup, and lifecycle callbacks used by codec-specific logic.

## Important APIs/Data Structures
- `vdec_hevc_ops` exports `.start`, `.stop`, `.conf_esparser`, and `.vififo_level` for the generic Meson VDEC session code.
- `vdec_hevc_load_firmware()` requests a firmware blob, copies the first `MC_SIZE` bytes into coherent DMA memory, and uses `HEVC_IMEM_DMA_*` registers to load the microcode.
- `vdec_hevc_stbuf_init()` programs `HEVC_STREAM_*` registers from `amvdec_session` VIFIFO physical address and size.
- AO power/isolation bits differ for `VDEC_REVISION_SM1` versus older SoCs.

## Control Flow
Startup enables `vdec_hevcf_clk` first on G12A/SM1, then `__vdec_hevc_start()` sets the HEVC clock rate, powers the block, resets it, enables DOS clocks, releases memory power-down and isolation, initializes the stream buffer, uploads firmware, calls `sess->fmt_out->codec_ops->start()`, and starts the firmware processor with `HEVC_MPSR`. Stop disables interrupts and firmware processor, calls codec stop if private state exists, re-isolates and powers down HEVC memory, then disables clocks.

## Dependencies
The file depends on Meson VDEC core/session structures, DOS/HEVC register definitions, `request_firmware()`, coherent DMA allocation, `clk` APIs, and AO `regmap_update_bits()`. It assumes `sess->fmt_out` provides a firmware path and codec operations compatible with this hardware block.

## Integration Points
`vdec_platform.c` assigns `&vdec_hevc_ops` to VP9 formats on GXL/GXM/G12A/SM1. The exported ops are consumed by the common VDEC scheduler and parser path, while codec-specific `start()`/`stop()` hooks supply format-specific register programming.

## Risks
Firmware loading busy-waits by polling the DMA control bit without delay, so a hung load spins until the counter reaches zero. Error handling in `__vdec_hevc_start()` disables `vdec_hevc_clk` but only the outer G12A/SM1 wrapper disables `vdec_hevcf_clk`; changes to this sequence could leak clock state. Power/isolation masks are revision-specific and easy to regress when adding SoCs. The static `mc_addr` and `mc_addr_map` locals are unnecessary for per-call state and could be misleading in future concurrent scenarios.

## Test/Build Signals
Build coverage comes through the Meson VDEC driver objects that include this file and through references to `vdec_hevc_ops` from platform format tables. Runtime signals are firmware request failures, firmware-size validation, DMA-load timeout logs, successful stream start/stop, and VP9 decode on platforms that select this backend.
