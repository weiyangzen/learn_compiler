# Research: sources/linux/drivers/net/wireless/ath/ath9k/hw.c

## Purpose

This file is the shared ath9k hardware core implementation. It initializes supported chip families, reads revisions and EEPROM, attaches hardware-family operation tables, resets and reprograms the MAC/BB/RF, manages power states, configures DMA, interrupts, timing, queues, RX filters, GPIO, TSF, beacon timers, capabilities, regulatory transmit power, generic timers, and hardware naming.

## Important APIs/Data Structures

- `ath9k_hw_init()` validates device IDs, calls `__ath9k_hw_init()`, attaches ops, initializes EEPROM/ANI/capabilities/MAC address, and initializes dynamic ACK state.
- `ath9k_hw_reset()` is the central reset/reprogramming routine for channel changes and device start; it preserves TSF and LED state, applies INI tables, configures opmode, queues, interrupts, timing, DMA, calibration, chain masks, descriptors, Bluetooth coexistence, DFS, and GPIO overrides.
- `ath9k_hw_setpower()` transitions among awake, full-sleep, and network-sleep modes.
- Capability and configuration APIs include `ath9k_hw_fill_cap_info()`, `ath9k_hw_init_global_settings()`, `ath9k_hw_set_txpowerlimit()`, `ath9k_hw_apply_txpower()`, and `ath9k_regd_get_ctl()`.
- General exported helpers include register wait/array utilities, TX time computation, channel-center calculation, RX filter get/set, PHY disable, hardware disable, opmode/multicast/BSSID/TSF helpers, beacon timer setup, GPIO helpers, generic timer APIs, alive/NAV checks, and `ath9k_hw_name()`.
- The file operates primarily on `struct ath_hw`, `struct ath_common`, `struct ath9k_channel`, `struct ath9k_hw_cal_data`, `struct ath9k_hw_capabilities`, and `struct ath_gen_timer`.

## Control Flow

- Initialization reads hardware revisions, rejects unsupported MAC versions, performs power-on reset, sets defaults/configuration, attaches AR9002 or AR9003 operations, wakes the chip, reads PHY revision, initializes calibration settings, disables PCIe for non-PCIe devices, initializes EEPROM and ANI, fills capabilities, loads MAC address, initializes hang checks, and marks the common state initialized.
- Reset first wakes hardware, saves noise floor/calibration context and TSF, optionally tries fast channel change, stops MCI/Bluetooth reset paths as needed, performs chip reset and PLL setup, processes INI tables, applies RF mode, board values, BSSID/opmode, RF frequency, queues, interrupts, QoS, global timings, DMA, calibration, descriptors, chain masks, BT coexistence, noise-floor calibration, watchdogs, GPIO overrides, and radar parameters.
- Fast channel change validates no pending TX, alive hardware, compatible channel flags, RF bus access, and calibration data before updating channel registers, RF frequency, clockrate, TX power, delta slope, spur mitigation, board values, BB state, and noise-floor calibration.
- Power management updates RTC force-wake/reset, STA power-save bits, WA register bits, MCI state, and `ah->chip_fullsleep` according to requested mode.
- Capability filling reads EEPROM regulatory/opmode/chainmask/RF silent/feature fields and revision predicates to derive band support, chain counts, GPIO masks, HT/EDMA/RAC/LDPC/SGI/DFS/MCI/PAPRD/WoW capability bits, descriptor lengths, and queue depths.

## Dependencies

- Includes `hw.h`, `hw-ops.h`, `ar9003_mac.h`, `ar9003_mci.h`, `ar9003_phy.h`, and `ath9k.h`.
- Relies heavily on register macros and revision predicates from ath9k headers, EEPROM callbacks in `ah->eep_ops`, and public/private operation callbacks attached by hardware-family files.
- Uses Linux kernel primitives for allocation, GPIO, endian/unaligned access, timekeeping, exports, delays, bit operations, and logging.
- Integrates with ath9k common regulatory, ANI, calibration, dynamic ACK, Bluetooth coexistence, DFS/radar, generic timer, and TX queue code.

## Integration Points

- HTC initialization in `htc_drv_init.c` calls `ath9k_hw_init()` after installing WMI-backed register ops, so all register access in this file goes through those callbacks for USB devices.
- Runtime mac80211 operations in `htc_drv_main.c` call reset, setpower, opmode, TSF, global settings, filters, and TX power functions from this file.
- TX/RX code calls RX enable, RX filter, multicast filter, TX queue setup/reset functions declared in related headers and implemented through the hardware core.
- Hardware-family attach functions supply the callbacks consumed through `hw-ops.h`, allowing this shared core to cover AR9002 and AR9003 style devices.

## Risks

- Reset ordering is hardware-sensitive. Moving PLL, INI, RF, queue, DMA, calibration, or descriptor setup can regress specific chip revisions.
- Many branches are revision-specific; broad predicates such as AR9300-or-later, AR9271, AR9330, AR9565, and SoC checks must remain precise.
- Register access can occur while hardware sleeps. WA register caching and power-wake sequencing exist to avoid unsafe reads in sleep states.
- Fast channel change must not run with pending TX, incompatible bands/modes, missing calibration, or hung hardware; otherwise it can leave PHY/RF state inconsistent.
- Capability derivation combines EEPROM and chip limits. Incorrect chainmask, band, or descriptor length values propagate into mac80211 registration and DMA/status handling.

## Test/Build Signals

- Build signal: exported symbols and operation wrappers must compile for USB and non-USB ath9k users, with optional BT/WoW/RFKILL paths gated correctly.
- Initialization signal: supported devices should complete revision read, reset, EEPROM init, capability fill, and MAC address setup; unsupported IDs should fail with `-EOPNOTSUPP`.
- Reset signal: start/channel-change paths should preserve TSF, configure the expected channel, complete calibration, and return zero without stuck RTC or RF bus errors.
- Power signal: repeated awake, network sleep, and full sleep transitions should not trigger wakeup warnings unless the device is unplugged.
- Capability signal: reported bands, chains, GPIOs, descriptor lengths, HT/EDMA/SGI/DFS/MCI/PAPRD flags, and antenna masks should match EEPROM and revision expectations.
