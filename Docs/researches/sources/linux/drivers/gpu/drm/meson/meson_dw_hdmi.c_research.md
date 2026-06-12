# Research: sources/linux/drivers/gpu/drm/meson/meson_dw_hdmi.c

## Purpose

This file implements the platform driver for the Amlogic Meson DesignWare HDMI transmitter block. It binds the generic Synopsys `dw_hdmi` bridge to Meson-specific TOP register access, HDMI PHY programming, hotplug handling, resets, clocks, regulators, and SoC-specific register layouts for GXBB, GXL/GXM, and G12A.

## Important APIs/Data Structures

- `struct meson_dw_hdmi` is the driver instance: it owns the `dw_hdmi_plat_data`, Meson DRM private pointer, MMIO base, reset controls, IRQ state, `dw_hdmi` handle, and upstream DRM bridge.
- `struct meson_dw_hdmi_data` abstracts SoC register access. Pre-G12A parts use indexed TOP/DWC address/data registers; G12A uses direct MMIO offsets.
- `meson_dw_hdmi_phy_ops` supplies `init`, `disable`, `read_hpd`, and `setup_hpd` callbacks to the DesignWare HDMI core.
- `meson_dw_hdmi_regmap_config` exposes DWC reads/writes as an 8-bit regmap for the generic bridge.
- `meson_dw_hdmi_platform_driver` registers a componentized platform driver with OF compatibles for `amlogic,meson-gxbb-dw-hdmi`, `gxl`, `gxm`, and `g12a`.

## Control Flow

Probe calls `component_add`; component bind allocates state, enables the optional HDMI regulator, acquires three resets, maps HDMITX registers, enables `isfr`, `iahb`, and `venci` clocks, creates the DWC regmap, registers the TOP IRQ, initializes hardware, and finally calls `dw_hdmi_probe`. Runtime mode enable enters through `dw_hdmi_phy_init`, which chooses RGB/YUV420 TMDS patterning, programs PHY bandwidth registers by SoC and pixel clock, resets the PHY repeatedly, gates VENC and HDMI paths, and restores the ENCI or ENCP source mux. HPD interrupts are split between a top-half that clears TOP status and a threaded handler that updates RX sense, emits DRM HPD, and notifies the bridge. Suspend asserts TOP reset; resume reruns initialization and resumes the generic HDMI bridge.

## Dependencies

The file depends on Linux clocks, regulators, resets, component framework, OF graph, regmap, DRM bridge/helper APIs, `drm/bridge/dw_hdmi.h`, and Meson-private `meson_drv.h`, `meson_dw_hdmi.h`, and `meson_registers.h`. HHI register writes use `priv->hhi`; VPU/VENC routing uses `priv->io_base` and `_REG()`.

## Integration Points

It is the hardware transceiver bridge behind `meson_encoder_hdmi.c`. Its `dw_hdmi` bridge is found by OF graph and chained behind the Meson HDMI encoder. The PHY init relies on `priv->venc.hdmi_use_enci`, which is selected by Meson VENC mode setup. HPD notifications feed both the DRM bridge chain and CEC/connector logic upstream.

## Risks

Register access is protected by a single static spinlock because TOP and DWC indexed windows share address/data semantics; incorrect locking would corrupt register transactions. PHY values are table-like magic constants and vary by SoC and TMDS clock; extending 4K, 10-bit, or new SoCs risks signal integrity regressions. `regmap_read_poll_timeout` results are ignored in several PLL/lock-related paths in sibling code, so HDMI failures may be difficult to diagnose. The top IRQ returns `IRQ_NONE` for core interrupt bit 0, relying on shared IRQ behavior.

## Test/Build Signals

Build coverage comes from enabling the Meson DRM HDMI driver with the DesignWare HDMI bridge in a kernel config. Runtime validation should include probe deferral paths, HPD connect/disconnect, EDID read, 480i/576i ENCI modes, progressive ENCP modes, YUV420 high-clock modes, suspend/resume, and mode changes across GXBB, GXL/GXM, and G12A.
