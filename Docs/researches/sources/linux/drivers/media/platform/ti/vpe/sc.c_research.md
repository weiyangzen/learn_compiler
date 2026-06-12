# Research: sources/linux/drivers/media/platform/ti/vpe/sc.c

## Purpose
`sc.c` implements the TI VIP/VPE scaler helper library. It prepares horizontal and vertical coefficient memory, computes scaler shadow registers for resize operations, dumps scaler registers, and maps scaler MMIO resources.

## Important APIs/Data Structures
Exported functions are `sc_dump_regs()`, `sc_set_hs_coeffs()`, `sc_set_vs_coeffs()`, `sc_config_scaler()`, and `sc_create()`. The implementation uses coefficient tables from `sc_coeff.h` and scaler state from `struct sc_data` in `sc.h`, including MMIO resource data and flags indicating that horizontal or vertical coefficients need loading.

## Control Flow
`sc_create()` allocates managed state, retrieves a named memory resource, and maps it. `sc_set_hs_coeffs()` chooses a horizontal coefficient set based on upscaling, equal scaling, or downscaling ratio after up to two decimation levels; it writes 32 phases for luma and chroma into coefficient memory with eight-tap row alignment while copying seven active taps. `sc_set_vs_coeffs()` performs similar selection for vertical coefficients and copies five active taps per aligned row. `sc_config_scaler()` clears feature bits, bypasses hardware for identical source/destination dimensions, otherwise enables linear scaling, sets horizontal decimation and accumulator increments, chooses vertical RAV for more than 4x downscale or polyphase otherwise, and fills the shadow register arrays for SC0-SC6, SC9, SC12, SC13, and SC24.

## Dependencies
The file depends on Linux IO, module, platform-device, allocation, and 64-bit division helpers. It includes `sc.h` for register definitions/state and `sc_coeff.h` for fixed coefficient tables.

## Integration Points
Higher-level VPE/VIP drivers allocate scaler state, call coefficient preparation into DMA/SRAM payload memory, call `sc_config_scaler()` while preparing register payloads, and use `load_coeff_h/load_coeff_v` to decide whether hardware coefficient memory must be updated. The helper is built as `ti-sc.o` when selected by Kbuild.

## Risks
The accumulator calculations divide by `dst_w - 1` and `dst_h - 1` in non-bypass paths, so callers must avoid unsupported one-pixel dimensions or validate them before calling. Ratio-to-index mapping must stay aligned with `sc_coeff.h` enum ordering and array dimensions. RAV setup for large vertical downscales uses signed intermediate adjustment and fixed-point factors that are sensitive to off-by-one changes. Register pointer arithmetic assumes the caller supplied shadow-register blocks laid out like the hardware payload.

## Test/Build Signals
Build signals include `CONFIG_VIDEO_TI_SC` compilation and exported-symbol resolution. Runtime validation includes no-scaling bypass, horizontal 2x/4x decimation selection, vertical RAV versus polyphase selection, correct coefficient load flags, register debug dumps, and visual/scaler output tests across upscaling, 1:1, moderate downscaling, and large downscaling.
