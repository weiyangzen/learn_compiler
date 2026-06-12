# Research: sources/linux/drivers/gpu/drm/bridge/imx/imx8mp-hdmi-pvi.c

## Purpose

This file implements the i.MX8MP HDMI Parallel Video Interface bridge. It connects an LCDIF-style input to the next HDMI bridge, programs sync/data-enable polarity, manages runtime PM, and proxies input bus-format negotiation downstream.

## Important APIs/Data Structures

- `struct imx8mp_hdmi_pvi` stores the DRM bridge, device pointer, and MMIO register base.
- `HTX_PVI_CTRL` bit macros define enable, LCDIF mode selection, and input/output polarity controls.
- `imx_hdmi_pvi_bridge_funcs` provides attach, atomic enable/disable, input bus format forwarding, and state helpers.

## Control Flow

- Probe allocates the bridge, maps resource 0, finds the next bridge from graph port 1, enables runtime PM, copies downstream timings, and adds the bridge.
- Attach chains this bridge to `bridge.next_bridge`.
- Atomic enable gets the adjusted mode and connector/bridge state, resumes runtime PM, sets LCDIF mode and enable, mirrors positive H/V sync flags into input/output polarity bits, derives data-enable polarity from downstream timings or bridge state, and writes `HTX_PVI_CTRL`.
- Atomic disable clears `HTX_PVI_CTRL` and drops runtime PM.
- Input bus format negotiation asks the next bridge for its input formats if it implements the callback.

## Dependencies

- DRM bridge, atomic helper, CRTC state, and OF graph helpers.
- Linux platform device, MMIO, runtime PM, and bitfield APIs.
- A downstream bridge reachable from the OF graph.

## Integration Points

- Device tree compatible is `fsl,imx8mp-hdmi-pvi`.
- This bridge usually sits before the i.MX8MP HDMI TX/DW HDMI bridge.
- The next bridge's timing flags can control DE polarity when present.

## Risks

- Probe enables runtime PM with `pm_runtime_enable()` but remove only disables it; failures between those points need cleanup discipline.
- Atomic enable uses `WARN_ON(pm_runtime_resume_and_get())`, treating any nonzero return as warning; negative errors skip programming.
- If the next bridge lacks `atomic_get_input_bus_fmts`, this bridge returns NULL and relies on upper-layer fallback behavior.
- Data-enable polarity source precedence between downstream timings and bridge state must match the full bridge chain.

## Test/Build Signals

- Build requires `CONFIG_DRM_IMX8MP_HDMI_PVI`.
- Probe should defer until the next bridge is registered.
- Modeset tests should verify HSync, VSync, and DE polarity bits for positive/negative modes and downstream timing flags.
- Runtime PM tests should check get/put balance across enable/disable.
