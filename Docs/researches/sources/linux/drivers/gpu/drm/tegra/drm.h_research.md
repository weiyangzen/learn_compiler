# Research: sources/linux/drivers/gpu/drm/tegra/drm.h

## Purpose

`drm.h` is the shared Tegra DRM driver header. It defines the global Tegra DRM object, render-client context interfaces, output connector/encoder wrapper, shared allocation/IOMMU helpers, output helper prototypes, DPAUX helper prototypes, framebuffer helper prototypes, and platform-driver declarations used by the module registration code.

## Important APIs and Data Structures

- `struct tegra_drm` stores the DRM device, optional shared IOMMU domain, DRM MM allocator, IOVA carveout domain, client list and lock, coordinate masks, pitch alignment, CRTC count, and optional display hub.
- `tegra_drm_to_host1x()` maps from Tegra DRM state to the parent host1x object.
- `struct tegra_drm_context` represents an opened client channel, including legacy ID, new UAPI mappings xarray, optional memory context, and host1x channel.
- `struct tegra_drm_client_ops` defines render-client callbacks for opening/closing channels, validating classes/address registers, submitting jobs, stream ID offsets, and memory-context support.
- `struct tegra_drm_client` embeds `host1x_client` and tracks list membership, DRM owner, shared channel, version, and ops.
- `struct tegra_output` wraps output device-tree/device state, bridge/panel/DDC/EDID/CEC/HPD resources, and embedded DRM encoder/connector.
- Function prototypes expose core submit, client registration, IOMMU attach/detach, low-level allocation, output lifecycle, DPAUX lifecycle, and framebuffer helpers.

## Control Flow

This header defines the contracts used by `drm.c` and subdrivers. Render clients register with `tegra_drm_register_client()`, open contexts via file-private state, and submit through `tegra_drm_submit()` or newer UAPI helpers. Display outputs probe resources into `struct tegra_output`, initialize connectors/encoders with `tegra_output_init()`, and use shared detect/get-modes/destroy helpers. DPAUX helpers connect output connectors to AUX transports. The platform-driver declarations are collected by `drm.c` for module registration.

## Dependencies

The header includes host1x, IOVA, GPIO consumer, DRM atomic/bridge/encoder/fixed/probe helpers, Tegra UAPI, and local `gem.h`, `hub.h`, and `trace.h`. It forward-declares fbdev, EDID, reset, and CEC types to keep cross-file coupling manageable.

## Integration Points

- Included by most Tegra DRM subdrivers in this subset: `dc.c`, `dpaux.c`, `dsi.c`, and `drm.c`.
- `extern struct platform_driver` declarations allow `drm.c` to register all subdrivers in one array.
- `struct tegra_output` is the common connector/encoder integration point for RGB, HDMI/SOR, DP, and DSI outputs.
- Client ops provide the boundary between generic Tegra DRM ioctls and engine-specific host1x command validation/submission.

## Risks

- This is a broad shared header; changes can trigger rebuilds or semantic shifts across display and render engines.
- `struct tegra_drm_client_ops` callbacks are security-sensitive because they gate userspace command submission validity.
- `struct tegra_output` owns several external resources with different lifetimes: bridge, panel, DDC, EDID, CEC notifier, HPD GPIO/IRQ, connector, and encoder.
- Global IOMMU and carveout fields must remain consistent with allocation/free helpers in `drm.c`.

## Test and Build Signals

Compilation of all Tegra DRM subdrivers is the primary build signal. Runtime validation comes from successful subdriver registration, output probing and connector detection, client channel open/submit/close paths, framebuffer creation, DPAUX attach/detach, and IOMMU-backed allocation/free behavior.
