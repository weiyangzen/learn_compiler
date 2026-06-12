# Research: sources/linux/drivers/gpu/drm/tegra/hub.c

## Purpose
`hub.c` implements the Tegra186/Tegra194 display hub and shared-plane support. It manages display hub clocks/resets, windowgroup ownership, shared plane creation, atomic plane programming, display hub atomic state, and hub-level clock selection.

## Important APIs/data structures
Key public functions include `tegra_display_hub_prepare()`, `tegra_display_hub_cleanup()`, `tegra_shared_plane_create()`, `tegra_display_hub_atomic_check()`, and `tegra_display_hub_atomic_commit()`. Important structures are `struct tegra_display_hub`, `struct tegra_windowgroup`, `struct tegra_shared_plane`, and `struct tegra_display_hub_state` from `hub.h`, plus `struct tegra_plane_state` from `plane.h`.

## Control flow
Probe obtains DMA mask, hub/display/DSC/head clocks, resets, windowgroup resets, child head clocks, initializes runtime PM, registers a host1x client, and populates child devices. Host1x init creates a DRM private object and stores `tegra->hub`. Shared plane creation initializes DRM universal planes with supported formats/modifiers and zpos. Atomic check validates format, tiling, UV pitch constraints, and adds plane/hub state. Atomic update assigns ownership, programs blending, scaling, addresses, YUV layout, color parameters, tiling surface kind, and enables the window. Hub atomic check picks the active display clock with the highest pixel rate; commit applies rate/parent and updates IHUB fetch meters.

## Dependencies
The file depends on DRM atomic helpers, host1x, Tegra DC register helpers, clocks, resets, runtime PM, platform child population, DMA masks, and `plane.c` helpers.

## Integration points
Display controllers create shared planes through this file on newer SoCs. The hub private object participates in DRM atomic commits. Windowgroups are associated with DC host1x clients and resumed/suspended when shared windows are prepared or cleaned up.

## Risks
Windowgroups are currently enabled unconditionally in prepare/cleanup due to missing finer-grained ownership timing. Shared plane ownership can fail if a window is already owned by another head. Scaling support is partly implemented despite comments noting limitations. Address high-bit handling for GPU sector layout depends on 64-bit DMA address support.

## Test/build signals
Signals include successful probe on Tegra186/194 display hubs, child DC population, shared plane creation, atomic commits using multiple heads, ownership transitions without warnings, and no failed hub clock/reset/runtime PM messages.
