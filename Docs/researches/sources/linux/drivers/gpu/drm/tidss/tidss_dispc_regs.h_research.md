# Research: sources/linux/drivers/gpu/drm/tidss/tidss_dispc_regs.h

## Purpose
Defines DISPC common, video-plane, overlay, video-port, and OLDI register offsets and bit masks used by `tidss_dispc.c` and `tidss_oldi.c`.

## Important APIs/Data Structures
`enum dispc_common_regs` indexes SoC-specific common register maps. The `REG()` macro resolves logical common registers through `dispc_common_regmap`. Numerous `#define` constants describe bit fields for IRQs, FIFOs, scaling, CSC, VP timing/control, OVR attributes, connection routing, and OLDI config.

## Control Flow
There is no executable flow. Runtime code first assigns `dispc_common_regmap` from a feature table, then uses these macros to generate offsets for `ioread32`/`iowrite32` operations.

## Dependencies
Relies on kernel bitfield masks such as `GENMASK` and register-map arrays defined in `tidss_dispc.c`. OLDI mode constants are consumed by OLDI and DISPC setup code.

## Integration Points
Used by DISPC register programming, IRQ translation, scaler/CSC setup, VP timing setup, initial routing, AM65x OLDI setup, and the newer OLDI bridge implementation.

## Risks
Incorrect offsets or masks directly program wrong hardware fields. `REG()` depends on a valid global common register map, so using common macros before initialization would be unsafe. Duplicate or stale constants can hide SoC-specific differences.

## Test/Build Signals
Build catches only syntax and missing macro dependencies. Runtime signs include successful reset/status reads, correct IRQ behavior, visible output timings, valid scaling, and no WARN paths from unexpected register programming.
