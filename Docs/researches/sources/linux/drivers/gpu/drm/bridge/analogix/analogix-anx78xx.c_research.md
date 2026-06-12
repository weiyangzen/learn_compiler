# Research: sources/linux/drivers/gpu/drm/bridge/analogix/analogix-anx78xx.c

## Purpose
This file implements the Analogix ANX78xx SlimPort transmitter DRM bridge. It drives an HDMI/TMDS receiver feeding a DisplayPort transmitter over multiple I2C slave pages, exposes a DP AUX channel for DPCD/EDID, manages HPD and INTP interrupts, and registers a legacy DRM connector as part of bridge attachment.

## Important APIs/Data Structures
- `struct anx78xx` is the driver state: DRM bridge, connector, AUX adapter, five I2C dummy clients/regmaps, cached EDID, DPCD buffer, GPIO/regulator platform data, chip ID, mutex, and power flag.
- `struct anx78xx_platform_data` holds `dvdd10`, HPD/powerdown/reset GPIOs, and HPD/INTP IRQ numbers.
- `anx78xx_bridge_funcs` provides attach/detach, mode validation, mode setting, enable, and disable.
- `anx78xx_connector_funcs` and helper funcs provide connector detect and EDID mode enumeration.
- `anx78xx_aux_transfer()` delegates DP AUX transactions to the shared I2C DPTX helper `anx_dp_aux_transfer()`.
- The OF match table maps ANX7808 and ANX781x variants to their per-page I2C address layouts.

## Control Flow
Probe allocates the bridge state, parses regulators/GPIOs, maps HPD and INTP IRQs, creates five dummy I2C clients, wraps each in regmap, powers the chip, reads and validates the device ID/version, installs threaded IRQs, and registers the DRM bridge. If no cable is present, the chip is powered back down until HPD.

Bridge attach registers the DP AUX adapter, initializes a DisplayPort connector, attaches it to the encoder, and registers the connector. Bridge enable calls `anx78xx_start()`, which powers all modules, enables interrupts, initializes RX/TX blocks, and then asserts downstream HPD. HDMI input status interrupts call `anx78xx_dp_link_training()`, which reads DPCD capabilities, powers the DP link, configures downspread/enhanced framing/link rate/lane count, writes sink link settings, and starts hardware link training. Training completion interrupts unmute and enable DP video output.

HPD/INTP handling is split. The HPD IRQ powers the chip and re-enables interrupts when a cable arrives while powered off. The INTP IRQ reads DP/common/HDMI status pages under the mutex, clears status bits, powers off and drops cached EDID on HPD lost, and notifies DRM hotplug events when the connection state changed.

## Dependencies
- Linux I2C, regmap, GPIO, regulator, interrupt, and OF APIs.
- DRM bridge, connector, EDID, atomic helper, probe helper, and DP helper APIs.
- Local register definitions from `analogix-anx78xx.h`, `analogix-i2c-dptx.h`, and `analogix-i2c-txcommon.h`.

## Integration Points
- Bound as an `i2c_driver` for `analogix,anx7808`, `analogix,anx7812`, `analogix,anx7814`, `analogix,anx7816`, and `analogix,anx7818`.
- Exposes a DRM bridge that upstream encoders attach to, but it rejects `DRM_BRIDGE_ATTACH_NO_CONNECTOR`, so it still creates its own connector.
- The AUX adapter is used by DRM DP helpers for DPCD and EDID-over-AUX reads.
- Hotplug events call `drm_helper_hpd_irq_event()` on the connector's DRM device.

## Risks
- Power state and interrupt handlers are tightly coupled; paths that access regmaps while powered off can fail or warn.
- Error unwinding must unregister all dummy I2C clients after partial setup.
- Cached EDID lifetime is manually managed and must be cleared on HPD lost and remove.
- The driver relies on fixed register programming sequences and magic tuning values, including a reserved-bit write.
- Mode validation assumes a one-lane 5.4 Gbps limit and rejects clocks above 154 MHz, which constrains valid modes.

## Test/Build Signals
- Build coverage comes from enabling the Analogix ANX78xx bridge driver and its local helper objects.
- Probe success is signaled by device ID/version logging and bridge registration.
- Runtime signals include HPD IRQ delivery, DPCD reads, EDID mode enumeration, hardware link-training finish interrupts, and visible DP output.
- Failure paths log regulator/GPIO, I2C reservation, regmap, DPCD, EDID, and initialization errors.
