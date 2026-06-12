# Research: sources/linux/drivers/gpu/drm/imx/dcss/dcss-dev.h

## Purpose
This header defines DCSS core private structures, register access helpers, SoC type data, and public APIs shared among DCSS submodules.

## Important APIs/Data Structures
- Register helper macros `dcss_writel`, `dcss_readl`, `dcss_set`, `dcss_clr`, `dcss_toggle`, and `dcss_update`.
- `struct dcss_type_data`: SoC-specific submodule offsets.
- `struct dcss_dev`: central device object with submodule pointers, clocks, OF port, output type, and disable callback/completion.
- `enum dcss_ctxld_ctx_type`: context-loader DB, SB high-priority, and SB low-priority channels.
- Prototypes for core device, PM ops, BLKCTL, CTXLD, DPR, DTG, SS, and scaler APIs.

## Control Flow
Submodules include this header to access the central `dcss_dev`, enqueue context-loader writes, and call peer submodule helpers. The driver core creates/destroys `dcss_dev` and KMS/CRTC code invokes display enable/disable helpers.

## Dependencies
- DRM fourcc/plane headers, Linux MMIO/PM helpers, and videomode types.
- Implementations spread across DCSS source files, including files not in this work item.

## Integration Points
- `dcss-drv.c` uses `dcss_dev_create()`, `dcss_dev_destroy()`, and lookup helpers.
- `dcss-dev.c` owns submodule initialization and PM operations.
- `dcss-crtc.c` and DPR/CTXLD modules coordinate through the APIs declared here.

## Risks
- This is a private cross-module header; changes can affect many DCSS files at once.
- SoC offsets must match hardware type data, or submodules map wrong registers.
- Raw submodule pointers require initialization order discipline.

## Test/Build Signals
- Compile/link failures catch missing implementations or signature changes.
- Runtime probe validates type-data offsets, clocks, and submodule initialization.
