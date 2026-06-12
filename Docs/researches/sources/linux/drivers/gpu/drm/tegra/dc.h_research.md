# Research: sources/linux/drivers/gpu/drm/tegra/dc.h

## Purpose

`dc.h` is the display-controller contract for the Tegra DRM driver. It defines the CRTC/controller state objects, SoC capability descriptors, window programming data, public DC helper prototypes, RGB output hooks, and a large register map for legacy DC and nvdisplay register programming.

## Important APIs and Data Structures

- `struct tegra_dc_state` extends `drm_crtc_state` with clock parent, pixel clock, shift-clock divider, and pending plane update mask.
- `struct tegra_dc_stats` tracks frame, vblank, underflow, and overflow counts, both rolling and total.
- `struct tegra_windowgroup_soc` maps nvdisplay window-group indices to display heads and window lists.
- `struct tegra_dc_soc_info` describes feature flags and per-generation behavior: background color, interlacing, cursor, block-linear and sector layouts, legacy blending, pitch alignment, powergate, coupled PM, nvdisplay, formats, modifiers, and bandwidth/filter quirks.
- `struct tegra_dc` is the central per-controller object embedded in platform and host1x lifecycles.
- `struct tegra_dc_window` is the normalized programming description used by `dc.c` to write plane/window registers.
- Inline helpers convert generic DRM/host1x objects to Tegra DC types and wrap traced MMIO read/write.
- Public DC APIs include `tegra_dc_has_output()`, `tegra_dc_commit()`, `tegra_dc_state_setup_clock()`, and `tegra_crtc_atomic_post_commit()`.

## Control Flow

This header does not implement runtime flow, but it shapes the flow in `dc.c`. Output drivers stage clock requirements in `tegra_dc_state`, plane updates are converted into `tegra_dc_window`, and CRTC state is committed by writing register constants from this header. The register definitions encode display command, interrupt, timing, cursor, blending, window, buffer address, input-scaler, and nvdisplay window-group offsets used throughout atomic enable, plane update, cursor update, and IRQ paths.

## Dependencies

The header includes Linux host1x declarations, DRM CRTC declarations, and local `drm.h` for Tegra DRM-wide types. It references clock, reset, MMIO, DRM, host1x syncpoint, Tegra BO tiling, and output structures that are defined or forward-declared elsewhere.

## Integration Points

- Included by `dc.c` for all display-controller implementation logic.
- Included by output implementations such as DSI and RGB/HDMI/SOR code to access CRTC clock setup and DC register helpers.
- `extern struct platform_driver tegra_dc_driver` is declared in `drm.h`, while the object layout in this header lets the platform driver register with host1x and DRM.
- Register constants are part of the local integration surface for debugfs register dumps and SoC-specific register programming.

## Risks

- Many register offsets and bit masks are shared across legacy and nvdisplay paths but not always semantically identical; incorrect reuse can program the wrong register bank.
- Several macros contain noted width limitations for Tegra186 and later, so assumptions around masks can truncate coordinates or sizes.
- `struct tegra_dc_soc_info` is feature-flag dense; adding a new SoC requires coordinated updates in `dc.c`, plane helpers, modifiers, and output code.
- Inline MMIO helpers trace every access, so changing them affects instrumentation and all users.

## Test and Build Signals

Compilation of `dc.c` and output drivers validates this header's type and macro consistency. Runtime validation appears through DC debugfs register dumps, atomic-check failures, vblank/underflow counters, and platform probe success across the OF compatibles whose SoC data populates `tegra_dc_soc_info`.
