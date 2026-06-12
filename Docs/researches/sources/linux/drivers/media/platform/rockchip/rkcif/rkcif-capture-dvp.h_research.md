# Research: sources/linux/drivers/media/platform/rockchip/rkcif/rkcif-capture-dvp.h

## Purpose
This header exposes the DVP capture module interface to the shared CIF platform driver. It is the public contract for DVP match data, entity registration, entity teardown, and interrupt dispatch.

## Important APIs/data structures
It declares `extern const struct rkcif_dvp_match_data rkcif_px30_vip_dvp_match_data` and `rkcif_rk3568_vicap_dvp_match_data`, which are consumed by platform match data. It also declares `rkcif_dvp_register()`, `rkcif_dvp_unregister()`, and `rkcif_dvp_isr()`.

## Control flow
The header itself has no executable flow. Its declarations allow `rkcif-dev.c` to select a DVP implementation from the compatible-specific `struct rkcif_match_data`, register DVP media entities during probe, dispatch shared IRQs to the DVP handler, and unregister DVP entities during remove or probe failure.

## Dependencies
It includes `rkcif-common.h`, so all declared functions operate on `struct rkcif_device` and the declared match data type is visible. The return type `irqreturn_t` is also available through the common header's Linux/media include chain in this source set.

## Integration points
The main integration point is `rkcif-dev.c`, which references the match data symbols in its OF match table and calls the functions from probe/remove/ISR paths. `rkcif-capture-dvp.c` provides the definitions.

## Risks
Because this header exposes concrete SoC match data, any mismatch between these declarations and the definitions in `rkcif-capture-dvp.c` will break linking. The header does not hide DVP support behind compile-time feature guards, so all objects must be linked together when the CIF driver is built.

## Test/build signals
A successful build should resolve all three functions and both match data objects. A probe on `rockchip,px30-vip` or `rockchip,rk3568-vicap` exercises these declarations through platform match data.
