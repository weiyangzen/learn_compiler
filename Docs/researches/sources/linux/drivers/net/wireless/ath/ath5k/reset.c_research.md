# Research: sources/linux/drivers/net/wireless/ath/ath5k/reset.c

## Purpose
This file implements ath5k hardware reset, wakeup, clock, sleep, and power-mode handling. It is the central path used to bring AR5xxx MAC/PHY/RF hardware back to a usable state after attach, channel changes, recovery, and mode changes.

## Important APIs/Data Structures
- `ath5k_hw_register_timeout()` polls register bits or fields until hardware reaches an expected state.
- `ath5k_hw_htoclock()` and `ath5k_hw_clocktoh()` convert between microseconds and device clock units using `ath_common.clockrate`.
- `ath5k_hw_on_hold()` places PCI devices into warm reset while keeping enough state to save power.
- `ath5k_hw_nic_wakeup()` wakes the MAC/PHY, performs PCI or AHB reset sequencing, and programs PLL/PHY mode for the selected channel.
- `ath5k_hw_reset()` is the exported main reset routine. It validates mode, optionally attempts fast channel change, preserves selected registers, writes initvals, commits EEPROM-tuned PHY settings, restores state, initializes PCU/PHY/queues/DMA, and resets TSF.
- Internal helpers include `ath5k_hw_init_core_clock()`, `ath5k_hw_set_sleep_clock()`, `ath5k_hw_nic_reset()`, `ath5k_hw_wisoc_reset()`, `ath5k_hw_set_power_mode()`, `ath5k_hw_tweak_initval_settings()`, and `ath5k_hw_commit_eeprom_settings()`.

## Control Flow
The reset flow starts by normalizing unsupported fast-reset requests and disabling the 32 kHz sleep clock on AR5212-class hardware before accessing sensitive PHY registers. It validates the requested channel mode against chipset capabilities, then tries `ath5k_hw_phy_init(..., fast=true)` for supported fast channel changes. A full reset saves sequence counters, TSF on AR5211, LED state, and GPIO registers; performs any pending RF gain calibration; wakes and warm-resets the hardware; enables PHY access; writes mode-specific initvals; initializes core timing; applies hardware workarounds and EEPROM-derived analog/RF settings; restores saved state; initializes PCU, PHY, queues, and DMA; optionally reenables sleep clock; disables beaconing; and resets TSF.

Wakeup is split by bus and chipset generation. PCI devices use `AR5K_RESET_CTL` and polling; AHB/WiSoC devices toggle SoC reset registers directly. PLL and PHY mode selection depend on band, `channel->hw_value`, radio revision, and non-default bandwidth mode. Power-mode transitions write sleep-control and STA power-save bits, then poll for wake completion.

## Dependencies
The file depends on ath5k core state (`struct ath5k_hw`, capabilities, EEPROM data, current channel, bandwidth mode), register definitions and bit helpers from `reg.h`, and debug/logging helpers. It calls other ath5k subsystems for initvals, PHY initialization, PCU setup, queues, DMA, antenna switching, EEPROM mode selection, spur detection, gain calibration, and TSF reset. It also uses Linux PCI, platform device, timing delay, and `ieee80211_channel`/nl80211 band abstractions.

## Integration Points
- Called from ath5k attach/start/channel/recovery paths whenever hardware must be reinitialized.
- Provides timing conversion helpers consumed by other MAC timing code.
- Bridges EEPROM calibration data into live PHY/RF registers.
- Coordinates with RF-bank/gain code before rewriting RF buffers.
- Sets `ath_common.clockrate`, affecting duration calculations elsewhere in the driver.
- Handles both PCI/PCIe and AHB SoC reset behavior, making it a bus integration boundary.

## Risks
- Reset ordering is hardware-sensitive; moving PLL, initval, EEPROM, PHY, queue, or DMA steps can leave the card partially initialized.
- Timeout and wake polling failures surface as `-EIO`/`-EAGAIN`; callers must treat these as hardware recovery failures.
- PCIe devices intentionally avoid resetting the PCI core, while PCI devices may include it; mixing those paths can hang hardware.
- EEPROM-derived values are written directly into analog/PHY registers, so bad mode indexing or channel classification can degrade RF behavior.
- 32 kHz sleep-clock support is disabled by default due to known stability concerns; enabling it changes PHY access timing requirements.
- Fast channel change is intentionally limited to RF2413/RF5413 and falls back to full reset on failure.

## Test/Build Signals
- Build coverage requires ath5k with register, EEPROM, PHY, queue, DMA, and bus support available.
- Runtime signals include successful interface bring-up, channel changes, suspend/resume or hold/wakeup transitions, and absence of reset timeout logs.
- Hardware smoke tests should cover 2.4 GHz/5 GHz modes, half/quarter/turbo bandwidth where supported, PCIe versus PCI/AHB variants, and recovery from failed fast channel change.
