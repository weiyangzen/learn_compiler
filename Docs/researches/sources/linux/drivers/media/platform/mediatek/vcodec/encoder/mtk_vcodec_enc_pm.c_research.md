# Research: sources/linux/drivers/media/platform/mediatek/vcodec/encoder/mtk_vcodec_enc_pm.c

## Purpose

This file implements encoder power and clock helpers. It discovers encoder clocks from devicetree, wraps runtime PM power-on/off, and enables/disables all encoder clocks around hardware access.

## Important APIs/Data Structures

- `mtk_vcodec_init_enc_clk()` populates `mtk_vcodec_pm.venc_clk` by reading `clock-names` and resolving each clock with `devm_clk_get()`.
- `mtk_vcodec_enc_pw_on()` calls `pm_runtime_resume_and_get()`.
- `mtk_vcodec_enc_pw_off()` calls `pm_runtime_put()`.
- `mtk_vcodec_enc_clock_on()` enables each configured encoder clock in order and unwinds previously enabled clocks on failure.
- `mtk_vcodec_enc_clock_off()` disables clocks in reverse order.

## Control Flow

- Probe calls `mtk_vcodec_init_enc_clk()` before enabling runtime PM.
- Encode dispatch calls power-on, clock-on, backend encode, clock-off, and power-off through `venc_if_encode()`.
- Failure during clock-on disables already-enabled clocks and returns without powering off directly; the caller owns the surrounding PM sequence.

## Dependencies

- Linux clock framework, OF property helpers, and runtime PM.
- Encoder device structures from `mtk_vcodec_enc_drv.h`.
- Common `struct mtk_vcodec_pm`, `struct mtk_vcodec_clk`, and `struct mtk_vcodec_clk_info` definitions from MediaTek common headers.

## Integration Points

- Used by `mtk_vcodec_enc_drv.c` during probe and by `venc_drv_if.c` during encode operations.
- Devicetree `clock-names` controls the number and order of clocks.
- Runtime PM state is attached to `pm->dev`, which is initialized from the platform device.

## Risks

- Missing or empty `clock-names` makes probe fail with `-EINVAL`.
- `mtk_vcodec_enc_clock_on()` logs failures and unwinds clocks but has `void` return type, so callers cannot directly abort on clock-enable failure.
- Clock ordering must match hardware requirements and devicetree definitions.
- Runtime PM get/put balance depends on callers following the intended wrapper sequence.

## Test/Build Signals

- Probe should fail clearly if clocks are absent or cannot be acquired.
- Runtime encode should show balanced PM usage and no clock enable leaks over repeated streamon/streamoff.
- Fault injection on a later clock enable should verify earlier clocks are disabled.
