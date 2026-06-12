# Research: sources/linux/drivers/media/platform/rockchip/rkisp1/rkisp1-common.h

## Purpose
This header defines the shared RKISP1 driver model: feature flags, pad IDs, stream IDs, SoC info, async sensor metadata, CSI/ISP/capture/stats/params/resizer/debug/device structures, register helpers, and cross-module function declarations.

## Important APIs/data structures
Critical structures include `rkisp1_info`, `rkisp1_sensor_async`, `rkisp1_csi`, `rkisp1_isp`, `rkisp1_capture`, `rkisp1_stats`, `rkisp1_params`, `rkisp1_resizer`, `rkisp1_debug`, `rkisp1_device`, and `rkisp1_mbus_info`. Feature flags drive variant support for internal CSI-2, main stride, selfpath, dual crop, 34-bit DMA, BLS, and companding. Inline helpers include `rkisp1_write()`, `rkisp1_read()`, and `rkisp1_path_count()`.

## Control flow
The header itself has no runtime flow, but it defines module orchestration. `rkisp1-dev.c` owns `rkisp1_device`; entity modules fill substructures and register video/subdev nodes; ISR declarations let platform IRQ code fan out to ISP, CSI, and capture handlers; params/stats hooks are called from ISP frame completion.

## Dependencies
It includes Linux clock/interrupt/mutex/config headers, media controller, V4L2 controls/devices, vb2 V4L2, and `rkisp1-regs.h`.

## Integration points
Every listed RKISP1 C file depends on this header. The Makefile links additional modules whose APIs are declared here: resizer, stats, and params. Debugfs declarations are conditional on `CONFIG_DEBUG_FS`.

## Risks
The local source contains duplicated documentation lines, which are harmless, but any structural field change is high risk because the driver shares embedded subobjects across modules. `rkisp1_path_count()` derives array usage from feature flags, so incorrect SoC feature data can register or access the wrong number of paths.

## Test/build signals
A complete build of `rockchip-isp1.o` validates declarations against all modules. Runtime coverage should include SoCs with and without selfpath, with internal CSI-2, and with i.MX8MP-specific DMA/gasket features.
