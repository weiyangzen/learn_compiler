# Research: sources/linux/drivers/net/wireless/realtek/rtw89/rtw8852bt.c

## Purpose

`rtw8852bt.c` defines the RTL8852BT chip descriptor and chip operation callbacks. It covers firmware naming, PCI queue quota and DLE memory profiles, H2C/C2H register maps, interrupt-mask metadata, RF-kill GPIOs, DIG/EDCCA register maps, Bluetooth coexistence parameters, power on/off sequencing, channel-change helpers, RF calibration orchestration, and exported `rtw8852bt_chip_info`.

## Important APIs and Data Structures

- Firmware identity macros: `RTW8852BT_FW_BASENAME`, `RTW8852BT_FW_FORMAT_MAX`, and `RTW8852BT_MODULE_FIRMWARE`.
- PCI queue/memory data: `rtw8852bt_hfc_chcfg_pcie`, `rtw8852bt_hfc_pubcfg_pcie`, `rtw8852bt_hfc_param_ini_pcie`, and `rtw8852bt_dle_mem_pcie`.
- Register metadata: `rtw8852bt_h2c_regs`, `rtw8852bt_c2h_regs`, `rtw8852bt_wow_wakeup_regs`, `rtw8852bt_page_regs`, `rtw8852bt_dcfo_comp`, `rtw8852bt_imr_info`, `rtw8852bt_rrsr_cfgs`, `rtw8852bt_rfkill_regs`, `rtw8852bt_dig_regs`, and `rtw8852bt_edcca_regs`.
- Coexistence data: `rtw89_btc_8852bt_rf_ul`, `rtw89_btc_8852bt_rf_dl`, `rtw89_btc_8852bt_mon_reg`, and RSSI threshold arrays.
- Chip callbacks: `rtw8852bt_pwr_on_func`, `rtw8852bt_pwr_off_func`, `rtw8852bt_bb_reset`, `rtw8852bt_set_channel`, `rtw8852bt_set_channel_help`, RFK wrappers, and BTC helpers.
- `rtw8852bt_chip_ops`: central callback table consumed by the core driver.
- `rtw8852bt_chanctx_listener`: binds RFK channel-context callback to `rtw8852bt_rfk_chanctx_cb`.
- `rtw8852bt_chip_info`: exported `struct rtw89_chip_info` for the bus entry file.

## Control Flow

Power-on sequencing writes system power, platform, XTAL SI, isolation, and MAC function-enable registers, polling readiness bits before enabling DMAC/CMAC blocks. Power-off reverses XTAL and power states, disables BB reset bits, polls `APFM_OFFMAC`, and enters software low-power state.

Channel setup enters through `rtw8852bt_set_channel()`, which delegates MAC and BB channel programming to shared 8852B-family helpers and RF programming to `rtw8852bt_set_channel_rf()` from the RFK file. `rtw8852bt_set_channel_help()` brackets a channel change by stopping scheduler TX, disabling PPDU status/TSSI/ADC, resetting BB, then restoring those states afterward.

RFK initialization resets TSSI mode flags, clears MCC RFK state, initializes DPK, then runs RCK, DACK, and RX DCK. Per-channel RFK records MCC channel information, notifies coexistence, runs RX DCK, IQK, TSSI, and DPK with BT time preservation around the longer steps, then sends RF notification firmware state. Periodic RFK tracking only calls DPK tracking.

BTC setup derives antenna, RFE, BT position, and workaround fields from `rtwdev->btc.ver` and efuse data. TX power coexistence control decodes one 32-bit value into all-time and grant-BT TXAGC controls.

## Dependencies

The file directly includes `coex.h`, `fw.h`, `mac.h`, `phy.h`, `reg.h`, `rtw8852bt.h`, `rtw8852bt_rfk.h`, and `rtw8852b_common.h`. Within this work item it depends on the declarations in `rtw8852bt.h` and the RFK entry points in `rtw8852bt_rfk.h`.

## Integration Points

- Bus modules use `rtw8852bt_chip_info` when building their `rtw89_driver_info`.
- Core chip dispatch uses `rtw8852bt_chip_ops` for power, channel, RFK, TX power, descriptor, firmware H2C, BTC, and scheduler operations.
- Firmware loading uses the module firmware name generated from `rtw89/rtw8852bt_fw`.
- Channel-context handling calls `rtw8852bt_rfk_chanctx_cb` through `rtw8852bt_chanctx_listener`.
- WoWLAN support is exposed under `CONFIG_PM` with magic-packet and disconnect flags.
- BTC integration is wired through chip info monitor registers, RF parameters, thresholds, and chip ops.

## Risks

- Power sequencing is register- and timing-sensitive; missing a poll failure or changing XTAL SI order can prevent MAC bring-up or shutdown.
- `rtw8852bt_chip_info` intentionally leaves several table pointers null. Consumers must tolerate those nulls for this variant.
- RFK ordering is important: RX DCK, IQK, TSSI, and DPK are sequenced with coexistence notifications and BT time preservation.
- DBCC and channel-context paths make TSSI and DPK path selection stateful; wrong PHY/path assumptions could calibrate the wrong chain.
- BTC RFE interpretation handles only `fcxinit == 7`; other versions return without setting module information.
- Queue quota, DLE memory, DMA masks, and firmware H2C/C2H registers must match the bus entry that uses this chip descriptor.

## Test and Build Signals

- Build should validate exported `rtw8852bt_chip_info`, all chip-op signatures, and RFK prototypes from `rtw8852bt_rfk.h`.
- Probe should request the `rtw89/rtw8852bt_fw` firmware name and expose 2.4 GHz/5 GHz support with 20/40/80 MHz bandwidths.
- Runtime signals include successful MAC power on/off, firmware H2C/C2H exchange, channel changes, RF-kill GPIO reporting, WoWLAN registration under PM, and stable association traffic.
- RFK debug logs should show RCK/DACK/RX DCK/IQK/TSSI/DPK execution on init and channel changes without timeout or invalid RF data messages.
