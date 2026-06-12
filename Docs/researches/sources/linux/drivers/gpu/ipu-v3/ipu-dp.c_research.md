# Research: sources/linux/drivers/gpu/ipu-v3/ipu-dp.c

## Purpose
This file controls the IPUv3 Display Processor flows. It manages foreground/background flow objects, global alpha, foreground window position, display colorspace conversion, foreground channel enable, and module reference counting.

## Important APIs/Data Structures
- `struct ipu_dp` represents a foreground or background endpoint with flow id, ownership, foreground flag, and input colorspace.
- `struct ipu_flow` groups foreground/background DPs, output colorspace, register base, and private pointer.
- `struct ipu_dp_priv` stores the SRM/DP MMIO base, three flows, mutex, use count, and IPU/device pointers.
- Exported APIs include `ipu_dp_set_global_alpha()`, `ipu_dp_set_window_pos()`, `ipu_dp_setup_channel()`, `ipu_dp_enable()`, `ipu_dp_enable_channel()`, `ipu_dp_disable_channel()`, `ipu_dp_disable()`, `ipu_dp_get()`, and `ipu_dp_put()`.

## Control Flow
`ipu_dp_init()` maps the DP/SRM register block, initializes three flow bases (`DP_SYNC`, `DP_ASYNC0`, `DP_ASYNC1`), marks foreground objects, and initializes colorspaces as unknown. Clients acquire foreground or background endpoints through a packed flow number. Module enable/disable maintains a use count around `IPU_CONF_DP_EN`.

Channel setup records input/output colorspaces, decides whether CSC belongs after the combining unit, on the foreground path, or on the background path, writes CSC coefficients in `ipu_dp_csc_init()`, and calls `ipu_srm_dp_update()` for synchronized shadow-register update. Global alpha and foreground position similarly update DP registers and trigger SRM update. Foreground channel disable clears FG enable, adjusts CSC placement if needed, resets FG position, and optionally synchronizes on the next frame.

## Dependencies
The file depends on Linux export/kernel/types/errno/I/O/error helpers, DRM color management enums, `<video/imx-ipu-v3.h>`, and `ipu-prv.h`. It calls `ipu_srm_dp_update()` and common module enable/disable helpers.

## Integration Points
DP participates in display pipelines created by IPU CRTC clients. `ipu-common.c` assigns `IPU_DP_FLOW_SYNC_BG` to the DI0/DC5 CRTC path. DP consumes colorspace information from DRM/V4L2 format helpers and must coordinate with DC, DI, DMFC, and IDMAC display channels.

## Risks
- `ipu_dp_get()` checks and sets `in_use` without the private mutex, so external serialization is assumed.
- The `range` parameter is accepted by `ipu_dp_csc_init()` but the current coefficient paths use limited-range matrices for YUV-to-RGB paths.
- CSC placement depends on tracked foreground/background colorspaces; stale state can program conversion on the wrong side of the combiner.
- Use count underflow is clamped, hiding unbalanced `ipu_dp_disable()` calls.

## Test/Build Signals
Runtime signals include correct foreground/background blending, global alpha selection, window position updates on frame boundaries, expected RGB/YUV colors for BT.601 and BT.709 modes, and stable module reference counts. Compilation is covered through `imx-ipu-v3.o`.
