# Research: sources/linux/sound/soc/atmel/mchp-spdifrx.c

## Purpose
This file implements the Microchip S/PDIF receiver ASoC CPU DAI. It provides two-channel capture, exposes IEC958 channel-status/user-data/status controls, configures receiver data width and clock constraints, and uses DMAengine PCM to receive audio samples.

## Important APIs and Data Structures
- `struct mchp_spdifrx_dev` holds DMA capture data, software control cache, mutex, regmap, `pclk`, `gclk`, and `trigger_enabled`.
- `struct mchp_spdifrx_mixer_control` contains per-channel channel status, per-channel user data, and cached status bits such as unlocked, bad format, and signal.
- `mchp_spdifrx_ctrls` defines ALSA IEC958 controls for channel status, masks, subcode data, lock state, bad format, signal presence, and detected sample rate.
- Regmap callbacks define readable, writeable, volatile, and precious S/PDIF RX registers.

## Control Flow
Probe maps MMIO, initializes regmap, gets clocks, requests IRQ, enables runtime PM, sets capture DMA address, registers DMAengine PCM, and registers the component/DAI. DAI probe resets the hardware, writes default receiver mode, initializes completions, and installs controls. `hw_params()` rejects playback and non-stereo capture, encodes endian/data width, adjusts `gclk` minimum rate, and writes mode while holding the mutex. Trigger start enables overrun IRQ and receiver; trigger stop disables both. IRQ handling services block-end and channel-status-change events by reading hardware data into software caches and completing waiters.

## Dependencies
The driver uses ASoC, DMAengine PCM, regmap with MMIO, runtime PM, completions, mutexes, common clocks, and ALSA IEC958 control layouts. Device-tree matching selects the platform device.

## Integration Points
The device-tree compatible is `microchip,sama7g5-spdifrx`. ALSA userspace can read volatile IEC958 controls even when capture is not active; the driver either waits for IRQ-completed updates or directly refreshes cached registers depending on `trigger_enabled`. DMAengine captures from the S/PDIF receive data register.

## Risks
Several control paths temporarily resume the device and read status while coordinating with active capture. Incorrect `trigger_enabled` state can cause timeouts or stale information. `hw_params()` changes `gclk` while runtime PM normally owns clock enablement. The comment notes receiver status bits can be wrong when clocks are on but RX is disabled, so status reporting is hardware-state dependent.

## Test and Build Signals
Build signals include successful compilation with ASoC, PM runtime, and regmap. Runtime tests should verify stereo capture at supported formats/rates, IEC958 control reads with and without active capture, timeout behavior without input signal, overrun warning paths, and suspend/resume with regcache synchronization.
