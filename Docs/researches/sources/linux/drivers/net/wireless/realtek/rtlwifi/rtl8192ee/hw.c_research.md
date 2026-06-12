# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192ee/hw.c

## Purpose
`hw.c` is the RTL8192EE PCIe hardware orchestration layer. It powers the MAC up and down, loads firmware, programs PCIe DMA descriptors and MAC defaults, exposes the driver's `get_hw_reg`/`set_hw_reg` switchboard, reads EFUSE/EEPROM board data, manages beacon/network state, updates firmware rate masks, configures CAM security entries, and bridges Bluetooth coexistence hooks.

## Important APIs/Data Structures
- Public entry points declared by `hw.h`: `rtl92ee_hw_init()`, `rtl92ee_card_disable()`, `rtl92ee_read_eeprom_info()`, interrupt helpers, beacon helpers, security helpers, rate table updates, and BT coexistence initialization.
- `rtl_priv`, `rtl_hal`, `rtl_phy`, `rtl_mac`, `rtl_pci`, `rtl_ps_ctl`, and `rtl_efuse` are the main driver state containers consumed through rtlwifi accessors.
- `rtl92ee_set_hw_reg()` and `rtl92ee_get_hw_reg()` multiplex many `HW_VAR_*` operations into register writes, firmware H2C commands, or cached state changes.
- EFUSE-derived transmit power structures `txpower_info_2g` and `txpower_info_5g` are populated from `hwinfo` and copied into `rtl_efuse`.
- Static CAM address templates support WEP/default/group/pairwise key placement in `rtl92ee_set_key()`.

## Control Flow
Hardware initialization starts in `rtl92ee_hw_init()`: ASPM is disabled, existing MAC state and possible PCIe DMA hang are checked, `_rtl92ee_init_mac()` runs the RTL8192E power enable flow and programs descriptor bases, firmware is downloaded, MAC/BB/RF configuration functions are called, RF channel state is cached, default MAC policy is written, security CAM is reset/configured, ASPM is re-enabled, BT hardware setup runs, IQ calibration is performed, and dynamic-management state is initialized.

Power-down flows through `rtl92ee_card_disable()`, which drops link state, updates LEDs and media status, runs `_rtl92ee_poweroff_adapter()`, enters LPS/RF-off power sequences, optionally self-resets firmware, disables the MCU, and locks power-control registers. Firmware LPS helpers coordinate RPWM/CPWM state, clock-off timer scheduling, and pending TX-ring checks before allowing low-power clock state.

Runtime configuration is mostly event-driven through `rtl92ee_set_hw_reg()`: mac80211 and rtlwifi pass variables for address/BSSID/basic rates/SIFS/slot time/ACM/RCR/retry/RPWM/FW power mode/join report/AID/TSF/keepalive. Network-type changes call `_rtl92ee_set_media_status()`, which toggles beacon transmit and BSSID checking and emits LED actions. Rate adaptation builds a seven-byte RA mask command in `rtl92ee_update_hal_rate_mask()` and sends `H2C_92E_RA_MASK`.

## Dependencies
- Local RTL8192EE headers: `reg.h`, `def.h`, `phy.h`, `dm.h`, `fw.h`, `led.h`, `hw.h`, and `pwrseq.h`.
- Shared rtlwifi infrastructure: `wifi.h`, `efuse.h`, `base.h`, `regd.h`, `cam.h`, `ps.h`, `pci.h`, and `pwrseqcmd.h`.
- Linux/mac80211 types such as `struct ieee80211_hw`, `struct ieee80211_sta`, and `enum nl80211_iftype`.
- Firmware command helpers from `fw.c`/`fw.h`, PHY/RF helpers from `phy.c`, LED helpers from `led.c`, CAM helpers from the shared CAM layer, and power sequence arrays from `pwrseq.c`.

## Integration Points
- Called by the rtlwifi PCIe driver during probe/start, stop, interrupt processing, key install, association, scanning, and power-management transitions.
- Programs descriptor DMA addresses for all RTL PCI transmit queues plus RX queue, so it integrates directly with the PCI ring setup in shared rtlwifi PCI code.
- Sends firmware H2C commands for reserved pages, media status, power mode, P2P offload, keepalive, and rate adaptation.
- Consumes EFUSE layout constants and populates `rtl_efuse`, which later drives transmit-power programming in `phy.c`.
- Bluetooth coexistence state is parsed from EFUSE and handed to `btc_ops->btc_init_hw_config()` when coexistence support is enabled.

## Risks
- Initialization ordering is fragile: power sequence parsing, MAC reset, DMA descriptor programming, firmware load, PHY tables, RF programming, and IQK all depend on earlier state being valid.
- Many hardware waits are bounded only by small polling loops; timeout paths often log but continue, so partial hardware programming can be difficult to diagnose.
- `rtl92ee_set_hw_reg()` is a broad untyped switchboard over `u8 *val`; wrong caller data sizes can silently corrupt hardware state.
- EFUSE parsing uses dense offsets and channel-group mapping; a bad autoload path or default can affect regulatory transmit power and thermal calibration.
- Security CAM key placement differs for AP, mesh, adhoc, WEP, default keys, and pairwise keys, making regressions easy if mac80211 assumptions change.

## Test/Build Signals
- Build coverage requires this file to compile with the surrounding rtlwifi structures, constants, firmware helpers, and power-sequence arrays.
- Runtime diagnostics use `rtl_dbg()`, `RTPRINT()`, `pr_err()`, and `WARN_ONCE()` for initialization failures, unsupported network modes, invalid ACs, DMA hang detection, EFUSE autoload failure, and CAM allocation failures.
- Successful hardware bring-up is signaled by `rtl92ee_hw_init()` returning `0` after firmware download, PHY/RF configuration, IQK, and DM initialization.
