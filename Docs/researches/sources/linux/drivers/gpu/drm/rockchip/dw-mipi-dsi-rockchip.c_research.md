# Research: sources/linux/drivers/gpu/drm/rockchip/dw-mipi-dsi-rockchip.c

## Purpose
This file is the Rockchip platform adapter for the Synopsys DesignWare MIPI DSI host. It configures SoC-specific GRF lane/mux registers, calculates D-PHY lane rates and timing, supports optional external DPHYs, exposes the DSI block as a PHY for receive use cases, and integrates the DSI host into Rockchip DRM as a DRM encoder/component.

## Important APIs/data structures
`struct dw_mipi_dsi_rockchip` stores device resources, Rockchip encoder, MMIO base, GRF and clock handles, optional external PHY, DPHY provider state, lane/PLL settings, DesignWare host pointer, and SoC chip data. `struct rockchip_dw_dsi_chip_data` describes per-SoC register base, VOP mux values, lane config values, optional RX DPHY callbacks, feature flags, and lane count. Tables include `dppa_map` for PLL/HS frequency parameters and `hstt_table` for D-PHY transition timing.

## Control flow
Probe maps registers, picks chip data by resource start address, acquires optional external PHY and clocks, registers a PHY provider, and probes the DesignWare DSI core with Rockchip PHY and host ops. Host attach claims the controller as DSI, adds this component, and handles dual-DSI second-controller registration. Bind identifies dual-DSI master/slave roles, enables runtime PM and PLL reference clock, writes static GRF lane config, creates the DRM encoder, records the CRTC endpoint ID, and binds the DesignWare core. Encoder enable writes the active VOP mux. PHY callbacks compute lane Mbps, program internal test-interface PHY registers or configure the external PHY, and supply timing to the DesignWare core.

## Dependencies
The file depends on `drm/bridge/dw_mipi_dsi.h`, DRM MIPI DSI helpers, OF graph parsing, Rockchip DRM encoder state, clocks, runtime PM, regmap/syscon, PHY framework, and hardware bitfield helpers. Dual-DSI support depends on synchronous probing because one controller reads the other's driver data.

## Integration points
`rockchip_drm_drv.c` conditionally registers `dw_mipi_dsi_rockchip_driver`. The encoder atomic check sets Rockchip CRTC output mode (`P888`, `P666`, or `P565`) and DSI connector type. The host ops add/remove DRM components when a downstream MIPI DSI device attaches. The PHY provider path lets the same hardware be consumed as a MIPI DPHY by another block.

## Risks
The driver has many SoC-specific GRF constants; an incorrect base-address match or lane config breaks routing or PHY bringup. Dual-DSI role detection depends on `clock-master` properties and graph topology. The controller has mutually exclusive usage modes (`IDLE`, `DSI`, `PHY`) guarded by a mutex; misuse returns `-EBUSY`. PLL calculation can fail if no valid predivider/feedback divider exists. Internal PHY programming relies on undocumented or table-derived values.

## Test/build signals
Build requires `ROCKCHIP_DW_MIPI_DSI` and selected DesignWare DSI/PHY helpers. Runtime signals include successful panel attach, component bind, correct VOP mux programming, stable command transmission during panel preparation, valid dual-DSI operation when configured, DPHY lane rate within the table, and successful suspend/resume reprogramming of GRF state.
