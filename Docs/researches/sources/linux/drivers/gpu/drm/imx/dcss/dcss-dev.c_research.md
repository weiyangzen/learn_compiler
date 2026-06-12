# Research: sources/linux/drivers/gpu/drm/imx/dcss/dcss-dev.c

## Purpose
This file manages the core DCSS device lifetime, clocks, submodule initialization/teardown, runtime PM, and system suspend/resume.

## Important APIs/Data Structures
- `dcss_dev_create()` allocates and initializes a `struct dcss_dev` from platform resources and SoC type data.
- `dcss_dev_destroy()` tears down runtime PM, submodules, clocks, and OF references.
- `dcss_enable_dtg_and_ss()` and `dcss_disable_dtg_and_ss()` coordinate display timing/subsampler enable and deferred shutdown callback.
- `dcss_dev_pm_ops` exports runtime and system PM operations.

## Control Flow
Create obtains type data, memory resource, clocks, output port, initializes submodules with clocks enabled, sets up autosuspend runtime PM, and returns the device. Submodule init proceeds in block-control, context-loader, DTG, SS, DPR, and scaler order with reverse cleanup on failure. Runtime resume enables clocks, configures block control, and resumes context loader; runtime suspend suspends context loader and disables clocks. System suspend/resume wraps DRM mode-config suspend/resume around the same hardware clock/context handling.

## Dependencies
- Linux clocks, OF graph, platform resources, runtime PM, and managed allocation.
- DRM mode-config helper suspend/resume.
- DCSS submodule APIs declared in `dcss-dev.h`.

## Integration Points
- `dcss-drv.c` calls create/destroy during platform probe/remove.
- CRTC disable uses the deferred disable callback to shut off DTG/SS through context-loader completion.
- DPR/scaler/DTG/SS/CTXLD modules are initialized and owned here.

## Risks
- Clock enable helpers ignore individual `clk_prepare_enable()` failures.
- Submodule init returns without disabling clocks on some early failures until cleanup labels are reached; ordering must stay correct.
- Runtime PM state must remain synchronized with DRM atomic enable/disable.
- Device creation requires a `port@0` OF graph node.

## Test/Build Signals
- Probe errors report missing type data, memory resource, clocks, port, or submodule init failure.
- Runtime PM transitions validate clock and context-loader suspend/resume behavior.
