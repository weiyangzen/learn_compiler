# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/gr/fuc/hubgm107.fuc5.h

## Purpose
This generated-style header embeds the GM107 FECS/HUB Falcon microcode image used by the Nouveau GR engine when firmware is built into the driver rather than loaded from external signed blobs. It supplies the `gm107_grhub_data` data segment and `gm107_grhub_code` instruction segment consumed by `gm107.c`.

## Important APIs/Data Structures
The file defines two `static uint32_t` arrays: `gm107_grhub_data[]` and `gm107_grhub_code[]`. The data array is laid out with annotated offsets for HUB state such as MMIO list head/tail, GPC/ROP counts, command queue, current context, channel MMIO data, transfer data, and the HUB MMIO list base. The code array contains Falcon instructions with labels embedded as comments, including queue operations, register read/write helpers, command dispatch, context switch support, and firmware method handling.

## Control Flow
There is no C control flow in this header. Control flow exists inside the encoded Falcon instruction stream. At build time, `gm107.c` includes this file and wraps both arrays in a `struct gf100_gr_ucode`; during GR initialization the shared GF100 path loads the code into FECS IMEM and data into DMEM, then starts FECS so it can initialize and service context-control operations.

## Dependencies
The header depends on the including C file for `uint32_t` visibility and for registration in `struct gf100_gr_ucode`. Its semantic dependencies are the GF100/GM107 FECS loader, the GR context-control protocol, and the register-list layout expected by `gf100_gr_init_csdata()`.

## Integration Points
`gm107.c` includes this header and assigns `gm107_grhub_code` and `gm107_grhub_data` to `gm107_gr_fecs_ucode`. That ucode pointer is installed in `gm107_gr.fecs.ucode`, making it reachable through `gf100_gr_init_ctxctl_int()` when the driver uses internal firmware.

## Risks
The arrays are opaque binary firmware; small accidental edits can produce runtime-only failures. The annotated offsets must remain compatible with the FECS firmware protocol and the GR context image format. Because this is static internal firmware, it is unsuitable for chips requiring secure, signed external firmware.

## Test/Build Signals
A compile test catches syntax or symbol-name breakage. Runtime signals are FECS startup reaching the expected ready bit, successful context image size discovery/generation, no `FECS ucode error`, and successful channel creation on GM107-class devices.
