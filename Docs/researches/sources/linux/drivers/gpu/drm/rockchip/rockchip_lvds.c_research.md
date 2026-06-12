# Research: sources/linux/drivers/gpu/drm/rockchip/rockchip_lvds.c

## Purpose
`rockchip_lvds.c` implements the Rockchip LVDS/RGB output component for RK3288 and PX30-style hardware. It creates a DRM encoder and bridge connector for LVDS panels or downstream bridges, parses output/data-mapping properties, configures GRF/LVDS PHY state, powers panels, and integrates with the Rockchip component framework.

## Important APIs/Data Structures
- `struct rockchip_lvds` stores device resources, MMIO registers, GRF regmap, pclk, optional PHY, selected output type, LVDS data format, panel/bridge, Rockchip encoder, and pinctrl data.
- `struct rockchip_lvds_soc_data` supplies SoC-specific probe and encoder helper functions.
- `rockchip_lvds_encoder_atomic_check()` sets Rockchip CRTC state to LVDS output and P888 output mode.
- RK3288 helpers power on/off LVDS/TTL lanes, configure GRF format/source, and select VOP source.
- PX30 helpers power on/off GRF P2S/LVDS mode, configure format, and select VOP source.
- `rockchip_lvds_driver` is the platform driver; `rockchip_lvds_component_ops` binds/unbinds the DRM component.

## Control Flow
Probe allocates the LVDS object, matches SoC data, obtains the GRF regmap, runs SoC-specific initialization, stores driver data, and adds the component. Bind locates port 1 endpoints, resolves a panel or bridge, parses `rockchip,output` and remote `data-mapping`, initializes an LVDS encoder with possible CRTCs from OF graph, attaches helper callbacks, wraps panels in a bridge if needed, attaches a bridge connector, enables runtime PM, and releases OF references.

On encoder enable, the driver prepares the panel, powers LVDS hardware, writes GRF configuration, selects the active VOP source, and enables the panel. Disable reverses this sequence by disabling the panel, powering off hardware, and unpreparing the panel.

## Dependencies
- Uses DRM encoder, bridge, bridge-connector, panel, OF graph, atomic helper, and simple-KMS encoder APIs.
- Uses Linux component framework, syscon/regmap, clocks, runtime PM, reset/PHY/pinctrl helpers, and platform-driver APIs.
- Depends on `rockchip_drm_drv.h` for Rockchip encoder/CRTC state and output mode constants, plus `rockchip_lvds.h` for register definitions.

## Integration Points
- Registered as `rockchip_lvds_driver` and exposed in the shared Rockchip DRM driver declarations.
- Encoder `atomic_check` feeds VOP/VOP2 through `rockchip_crtc_state`.
- GRF VOP-source selection connects an LVDS output to the active display controller endpoint.
- Panels are exposed to DRM through either a panel bridge or an existing downstream bridge.

## Risks
- Error paths after power-on may unprepare the panel but do not always explicitly power off hardware before returning from enable failure.
- Output parsing defaults to RGB and data mapping defaults to VESA 18-bit; missing device-tree properties can therefore select unintended electrical behavior.
- PX30 only accepts LVDS output, while RK3288 supports RGB/LVDS/dual-LVDS; property validation must match hardware.
- OF node and bridge/panel lifetimes are delicate during bind error handling.

## Test/Build Signals
- Build should catch duplicated variable declarations or malformed duplicate function headers if they exist in this source snapshot.
- Runtime tests should cover RK3288 RGB, single LVDS, dual LVDS, PX30 LVDS, panel bridge creation, external bridge attachment, missing/invalid `rockchip,output`, missing/invalid `data-mapping`, and VOP endpoint routing.
- Hardware signals include panel prepare/enable sequencing, correct GRF bit writes, pclk/runtime-PM balance, and visible pixel format/mapping correctness.
