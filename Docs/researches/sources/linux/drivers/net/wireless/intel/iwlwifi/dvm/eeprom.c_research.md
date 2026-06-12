# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/dvm/eeprom.c

## Purpose
`eeprom.c` reads EEPROM or OTP NVM contents from hardware and parses them into `struct iwl_nvm_data`. It extracts MAC addresses, calibration versions, crystal and temperature calibration, radio configuration, antenna masks, SKU capabilities, channel/regulatory data, supported bands, HT capabilities, and maximum TX power.

## Important APIs/Data Structures
The main public APIs are `iwl_read_eeprom()` and `iwl_parse_eeprom_data()`. `iwl_read_eeprom()` allocates and fills a raw EEPROM/OTP blob from hardware. `iwl_parse_eeprom_data()` converts that blob into an allocated `struct iwl_nvm_data`.

Important internal layouts include `struct iwl_eeprom_calib_hdr`, `struct iwl_eeprom_channel`, and `struct iwl_eeprom_enhanced_txpwr`. Static EEPROM band arrays map EEPROM regulatory band slots to channel numbers. `iwl_cfg80211_rates` defines the legacy rates exposed in 2.4 GHz and 5 GHz supported-band structures.

Indirect addressing helpers include `iwl_eeprom_query16()`, `eeprom_indirect_address()`, and `iwl_eeprom_query_addr()`. Channel initialization uses `iwl_init_band_reference()`, `iwl_init_channel_map()`, `iwl_mod_ht40_chan_info()`, `iwl_eeprom_enhanced_txpower()`, and `iwl_init_sbands()`.

## Control Flow
At probe, `main.c` starts hardware and calls `iwl_read_eeprom()`. This detects whether NVM is OTP or EEPROM, verifies signature bits, acquires the EEPROM semaphore, initializes OTP access if needed, traverses OTP linked-list blocks when shadow RAM is unavailable, reads 16-bit words, releases the semaphore, and returns the raw blob.

After hardware is stopped again, `iwl_parse_eeprom_data()` allocates `struct iwl_nvm_data` with channel storage, queries fixed and indirect offsets, copies MAC and calibration fields, decodes radio and SKU bitfields, applies module parameter and config antenna overrides, validates antenna masks, and initializes mac80211 supported bands. Channel map initialization first creates valid 20 MHz channels from regulatory bands 1 through 5, then optionally applies enhanced TX power entries, then clears HT40 restriction bits from matching channels using EEPROM bands 6 and 7.

## Dependencies
The file depends on Linux types, allocation, and export headers; iwlwifi driver headers `iwl-drv.h`, `iwl-debug.h`, `iwl-io.h`, `iwl-prph.h`, `iwl-csr.h`, and `agn.h`; transport register access; and NVM/mac80211 helpers such as `iwl_init_sband_channels()`, `iwl_init_ht_hw_capab()`, `ieee80211_channel_to_frequency()`, and `iwlwifi_mod_params.disable_11n`.

## Integration Points
`main.c` owns the probe-time call sequence and stores the raw blob in `priv->eeprom_blob` for debugfs and parsed data in `priv->nvm_data` for the driver. `devices.c` uses parsed calibration and radio data for family-specific thermal/NIC setup. `mac80211.c` exposes the parsed bands, channels, rates, HT capabilities, and MAC addresses to cfg80211/mac80211. TX power code in `lib.c` uses `max_tx_pwr_half_dbm` derived here.

## Risks
NVM access is hardware-sensitive. Semaphore acquisition failures, bad signatures, OTP ECC errors, empty OTP, malformed linked lists, and register polling timeouts all abort probe. Indirect offsets are bounds-checked, but invalid EEPROM contents can still cause missing data and probe failure. Enhanced TX power parsing assumes a valid TXP length pointer and entry layout; incorrect data can produce wrong regulatory power limits. Channel flags directly control `NO_IR`, radar, and HT40 permissions, so mistakes affect regulatory behavior.

The parser allocates `struct iwl_nvm_data` for `IWL_NUM_CHANNELS`; changes to EEPROM band arrays must keep this count accurate. Antenna overrides may hide EEPROM errors, but zero TX or RX masks remain fatal.

## Test/Build Signals
Build signals include successful compilation of EEPROM and OTP paths. Runtime probe logs should show NVM type, channel debug output when enabled, valid antenna masks, valid EEPROM/calibration versions, and populated 2.4/5 GHz bands where supported. Negative test signals include graceful `-ENOENT`, `-EINVAL`, `-ENOMEM`, or timeout returns on bad signatures, empty OTP, ECC failure, invalid antennas, and unsupported NVM versions.
