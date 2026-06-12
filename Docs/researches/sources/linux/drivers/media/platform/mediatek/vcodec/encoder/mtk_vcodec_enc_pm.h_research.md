# Research: sources/linux/drivers/media/platform/mediatek/vcodec/encoder/mtk_vcodec_enc_pm.h

## Purpose

This header declares the encoder PM and clock helper functions used by the MediaTek encoder platform driver and backend dispatch layer.

## Important APIs/Data Structures

- `mtk_vcodec_init_enc_clk()` initializes encoder clock metadata for a device.
- `mtk_vcodec_enc_pw_on()` and `mtk_vcodec_enc_pw_off()` wrap runtime PM power transitions for `struct mtk_vcodec_pm`.
- `mtk_vcodec_enc_clock_on()` and `mtk_vcodec_enc_clock_off()` enable and disable encoder clocks.
- Includes `mtk_vcodec_enc_drv.h` for `struct mtk_vcodec_enc_dev` and shared PM types.

## Control Flow

- Probe initializes clocks once.
- Encode paths power on and enable clocks before hardware/firmware encode, then disable clocks and power off afterward.
- Teardown relies on runtime PM and devm-managed clock resources rather than explicit header-level cleanup APIs.

## Dependencies

- Depends on MediaTek common PM/clock structures made visible through the encoder driver header.
- Function implementations depend on Linux runtime PM and clock frameworks.

## Integration Points

- Included by `mtk_vcodec_enc_drv.c`, `mtk_vcodec_enc.c`, backend files, and `venc_drv_if.c`.
- Provides the PM boundary around codec backend `encode()` callbacks.

## Risks

- `mtk_vcodec_enc_clock_on()` has no status return, so users cannot observe per-clock enable failures except through logs.
- Power and clock calls must be balanced by convention.
- Any change to `struct mtk_vcodec_pm` in common headers impacts these declarations.

## Test/Build Signals

- Build validates all callers against the PM function declarations.
- Runtime testing should monitor balanced clock/runtime-PM usage during successful encode, failed encode, and stream abort paths.
