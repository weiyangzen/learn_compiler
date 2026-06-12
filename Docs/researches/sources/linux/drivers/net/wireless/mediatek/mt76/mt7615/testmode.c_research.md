# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7615/testmode.c

## Purpose
`testmode.c` implements MT7615 nl80211 testmode operations. It controls test-state transitions, test TX power/frequency-offset parameters, TX frame mode, RX path toggling, antenna/RF register overrides, register backup/restore, and dumping last RX measurement statistics.

## Important APIs/Data Structures
- `tm_change_map[]` maps local changed bits to mt76 testmode attributes for TX power control, TX power, and frequency offset.
- `reg_backup_list[]` and `rf_backup_list[]` identify BBP/antenna/RF registers that must be restored when leaving testmode.
- `mt7615_tm_set_tx_power()` builds an MCU `SET_TX_POWER_CTRL` payload from EEPROM data and optional per-chain test power.
- `mt7615_tm_reg_backup_restore()` lazily backs up registers on testmode entry and restores them when state returns to off.
- `mt7615_tm_set_rx_enable()` toggles RX/RXV start bits and RX disable bits.
- `mt7615_tm_set_tx_antenna()` programs PHY antenna and RF register masks.
- `mt7615_tm_set_state()`, `mt7615_tm_set_params()`, and `mt7615_tm_dump_stats()` implement `struct mt76_testmode_ops`.

## Control Flow
State changes update `mphy->test.state`, disable TX frame mode when leaving it, enable TX frame setup when entering it, and call `mt7615_tm_init()` for idle/off-like states. Transitioning between off and idle replays already-set test parameters by scanning `td->param_set`.

Parameter changes are ignored when entering/leaving off state. Otherwise, the code validates the TX antenna mask against the phy chainmask, calculates which known attributes changed, and applies them through MCU test commands or the TX power payload.

TX frame setup sends channel RX-path information, applies the requested antenna mask, disables RX while transmitting, and attaches the monitor vif to the test skb. Dump stats emits nested netlink attributes for frequency offset, RCPI, IB RSSI, and WB RSSI.

## Dependencies
- Includes `mt7615.h`, `eeprom.h`, and `mcu.h`.
- Depends on `CONFIG_NL80211_TESTMODE` fields in `struct mt7615_phy`.
- Uses RF accessors `mt7615_rf_rr()`/`mt7615_rf_wr()`, EEPROM power index helpers, and MCU commands declared in `mt7615.h`/`mcu.h`.
- Uses register macros from `regs.h` for antenna, RF interface, and RX arbiter controls.

## Integration Points
- `mt7615_testmode_ops` is exported for device initialization to attach mt76 testmode callbacks.
- Testmode interacts with normal channel/filter programming by calling `mt76_update_channel()` and `mt7615_ops.configure_filter()`.
- MCU test parameter updates must match firmware ATE command ids from `mcu.h`.

## Risks
- Direct RF and antenna register writes can leave hardware in a bad state if backup allocation fails or state transitions are interrupted.
- TX power payload indexes into EEPROM-derived data; invalid indices return `-EINVAL`, but firmware-side validation is still important.
- RX disable during TX frame mode affects both bands through the constructed mask; DBDC behavior needs hardware validation.
- `mt7615_tm_init()` unlocks and relocks `dev->mt76.mutex`, so callers must respect locking expectations.

## Test/Build Signals
- Build with `CONFIG_NL80211_TESTMODE` enabled should include the ops and test fields.
- Testmode should enter idle, set TX power/frequency offset, run TX frames, stop TX frames, and return off with registers restored.
- Dumped RX stats should include all four RCPI/RSSI entries and the last frequency offset.
