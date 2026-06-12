# Research: sources/linux/sound/soc/codecs/cs35l56-shared.c

## Purpose
This file contains the bus-agnostic CS35L56/CS35L63 support used by the ASoC codec driver and other CS35L56 users. It owns register defaults, regmap policy, firmware mailbox helpers, reset/hibernate sequencing, IRQ handling, DSP memory description, calibration storage/debugfs helpers, speaker-ID helpers, and exported register-map configurations for I2C, SPI, and SoundWire.

## Important APIs/Data Structures
- `cs35l56_set_asp_patch()` and `cs35l56_set_patch()` register known-reset-value patches for ASP, SoundWire, IRQ, user volume/mute, and posture registers.
- `cs35l56_mbox_send()`, `cs35l56_firmware_shutdown()`, and `cs35l56_wait_for_firmware_boot()` are the central DSP firmware handshake primitives.
- `cs35l56_system_reset()`, `cs35l56_runtime_suspend_common()`, and `cs35l56_runtime_resume_common()` implement common reset and runtime PM state transitions.
- `cs35l56_irq_request()` and `cs35l56_irq()` provide the shared threaded IRQ handler for amplifier short and overtemperature events.
- `cs35l56_init_cs_dsp()` fills a `struct cs_dsp` with HALO DSP memory regions.
- `cs35l56_get_calibration()`, `cs35l56_stash_calibration()`, `cs35l56_factory_calibrate()`, and the debugfs read/write helpers integrate with `cs-amp-lib` calibration data.
- `cs35l56_get_speaker_id()`, `cs35l56_check_and_save_onchip_spkid_gpios()`, `cs35l56_configure_onchip_spkid_pads()`, and `cs35l56_read_onchip_spkid()` resolve speaker IDs from vendor hooks, properties, host GPIOs, or on-chip GPIOs.
- Exported `cs35l56_regmap_i2c`, `cs35l56_regmap_spi`, `cs35l56_regmap_sdw`, `cs35l63_regmap_i2c`, and `cs35l63_regmap_sdw` encode bus endianness, cache type, volatile registers, readable registers, and precious DSP memory.

## Control Flow
Hardware initialization starts by waking the device or waiting after reset, reading revision, selecting the firmware register table, waiting for firmware boot, validating the device ID, exiting cache-only mode, reading secure and OTP status, logging firmware version, configuring interrupt masks, and reading the silicon UID. Runtime suspend waits for firmware PS3, clears BOOT_DONE, enters cache-only mode, and optionally writes the hibernate mailbox sequence using bypassed writes. Runtime resume wakes I2C/SPI devices with dummy transactions, waits for firmware boot while still cache-only, prevents auto-hibernate, checks whether registers reset, and syncs regcache. System reset enters cache-only before issuing either a SPI bus-locked two-stage reset or a bypassed mailbox reset sequence selected by silicon type/revision.

Calibration control resumes the device, waits for PS3, disables auxiliary noise gates, locks DSP power state, writes `CALI_NORM_EN`, sends the audio calibration mailbox command, polls `CAL_STATUS`, reads calibration coefficients, tags them with the silicon UID, and restores noise gates. Debugfs and ALSA-side users call the exported wrappers around the same common calibration and storage routines.

## Dependencies
The file depends on Linux regmap, runtime PM, debugfs, GPIO, SPI bus-locking, firmware polling helpers, `cs_dsp`/WMFW types, `cs-amp-lib`, and CS35L56 register definitions from `<sound/cs35l56.h>` and `cs35l56.h`. It imports `SND_SOC_CS_AMP_LIB` and `FW_CS_DSP` namespaces and exports many symbols in `SND_SOC_CS35L56_SHARED`.

## Integration Points
The ASoC core driver calls this layer during probe/init, DAI probe, firmware work, calibration controls, PM callbacks, IRQ setup, and remove. The SPI binding consumes `cs35l56_regmap_spi`, `cs35l56_common_probe()`, `cs35l56_init()`, and `cs35l56_irq_request()` via the core. SoundWire support is implied by exported SDW regmap configuration and the `is_soundwire` reset/resume arguments.

## Risks
The reset and hibernate paths rely on strict cache-only sequencing; any added register access between cache-only and bypassed reset/hibernate writes can break hardware synchronization. SPI reset requires exclusive bus locking because concurrent SPI traffic during soft reset is unsafe. Calibration is sensitive to DSP control names, algorithm IDs, silicon UID matching, secure-device restrictions, and runtime PM state. IRQ handling masks EINT20 forcibly and only reports selected critical faults, so changes to interrupt masks could expose shared-IRQ races or missed fault reporting.

## Test/Build Signals
This file exposes several functions through KUnit stubs and exports used by `cs35l56-test.c`, especially on-chip speaker-ID pad/read helpers and firmware naming support in the core. Build coverage requires the `SND_SOC_CS35L56_SHARED` users and namespace imports to resolve. Runtime validation signals include successful firmware boot polling, firmware version logging, silicon UID logging, IRQ fault logs, calibration debugfs/control behavior, and regcache sync after suspend/resume.
