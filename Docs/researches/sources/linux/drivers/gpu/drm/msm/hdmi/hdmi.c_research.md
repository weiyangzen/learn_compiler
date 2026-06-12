# Research: sources/linux/drivers/gpu/drm/msm/hdmi/hdmi.c

## Purpose

This file implements the core MSM HDMI platform/component driver. It owns probe-time resource discovery, PHY lookup, component bind/unbind, KMS modeset integration, IRQ dispatch, runtime power management, HDMI core mode enable/disable, and top-level driver registration.

## Important APIs/Data Structures

- `msm_hdmi_set_mode()` writes `REG_HDMI_CTRL` under `reg_lock` and handles HDMI-versus-DVI mode behavior.
- `msm_hdmi_irq()` dispatches one IRQ to HPD, DDC/I2C, and optional HDCP handlers.
- `msm_hdmi_get_phy()` resolves the `phys` phandle and retrieves the PHY driver's `struct hdmi_phy`.
- `msm_hdmi_init()` creates the ordered workqueue, DDC I2C adapter, and optional HDCP controller.
- `msm_hdmi_modeset_init()` creates the DRM bridge, optional downstream bridge link, bridge connector, encoder attachment, and IRQ request.
- `msm_hdmi_dev_probe()` allocates `struct hdmi`, maps MMIO/QFPROM, gets IRQ, regulators, clocks, optional extp clock, optional HPD GPIO, PHY, runtime PM, and registers as a DRM component.
- Runtime PM callbacks enable/disable regulators, pinctrl states, and clocks.
- Platform configs describe power regulator and clock names for 8960/8660-style and 8974+ style controllers.

## Control Flow

Probe matches a platform config from DT, allocates state, records optional next bridge, maps `core_physical`, records the physical base for HDCP, optionally maps QFPROM, gets IRQ, allocates and resolves regulator/clock arrays, gets optional `extp` clock and HPD GPIO, resolves the HDMI PHY, enables runtime PM, and adds the component. Component bind initializes workqueue/DDC/HDCP and stores HDMI in `priv->kms`. Modeset initialization later builds bridge and connector objects and requests the IRQ.

At runtime, bridge/audio/hpd code call into the shared `struct hdmi`. IRQ dispatch fans out to HPD, DDC, and HDCP submodules. Runtime resume enables regulators, selects default pinctrl, and prepares clocks; suspend disables clocks, selects sleep pinctrl, and disables regulators. Driver register/unregister also registers/unregisters HDMI PHY drivers.

## Dependencies

The file depends on Linux platform, OF, GPIO, pinctrl, clock, regulator, runtime-PM, component framework, and IRQ APIs; DRM bridge connector and HDMI state helpers; MSM KMS private structures; and HDMI submodules declared in `hdmi.h`.

## Integration Points

The MSM DRM master binds this component and later calls `msm_hdmi_modeset_init()`. `hdmi_bridge.c` consumes the `struct hdmi` for modeset power sequencing. `hdmi_audio.c`, DDC/I2C, HPD, HDCP, and PHY modules are integrated through pointers initialized here. Device tree compatible strings select platform power resources and the `phys` phandle selects the PHY implementation.

## Risks

Resource acquisition is split between probe, bind, and modeset init, so failure unwinds must keep PHY references, workqueues, I2C, HDCP, and connector state balanced. `msm_hdmi_set_mode()` depends on `connector->display_info.is_hdmi`, so it must be called after connector setup. Runtime resume failure after regulators are enabled only selects sleep pinctrl and does not explicitly disable regulators in the local fail path. Optional QFPROM absence is tolerated, but HDCP users must handle `NULL`.

## Test/Build Signals

Build coverage should include HDMI enabled with and without HDCP. Runtime validation includes probe deferral until PHY is ready, successful component bind/unbind, DDC and HPD IRQ dispatch, connector creation, runtime PM transitions around bridge enable/disable, extp clock rate programming when present, and HDMI/DVI mode toggling through `REG_HDMI_CTRL`.
