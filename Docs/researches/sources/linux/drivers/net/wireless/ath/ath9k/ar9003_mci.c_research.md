# Research: sources/linux/drivers/net/wireless/ath/ath9k/ar9003_mci.c

## Purpose
`ar9003_mci.c` implements the AR9003 MCI Bluetooth coexistence hardware protocol for ath9k. It programs MCI DMA buffers, resets and wakes the remote Bluetooth side, exchanges generic payload messages (GPM), coordinates WLAN/BT calibration, switches coexistence behavior between 2.4 GHz and 5 GHz operation, and exposes state/query helpers to the ath9k core and BT coexistence code.

## Important APIs/Data Structures
- Public/exported entry points include `ar9003_mci_setup`, `ar9003_mci_cleanup`, `ar9003_mci_send_message`, `ar9003_mci_state`, `ar9003_mci_get_interrupt`, `ar9003_mci_get_next_gpm_offset`, `ar9003_mci_set_bt_version`, and `ar9003_mci_send_wlan_channels`.
- Ath9k internal helpers include `ar9003_mci_reset`, `ar9003_mci_stop_bt`, `ar9003_mci_init_cal_req`, `ar9003_mci_init_cal_done`, `ar9003_mci_start_reset`, `ar9003_mci_end_reset`, `ar9003_mci_check_bt`, `ar9003_mci_2g5g_switch`, `ar9003_mci_bt_gain_ctrl`, `ar9003_mci_set_power_awake`, and `ar9003_mci_get_max_txpower`.
- State is stored primarily in `struct ath9k_hw_mci` at `ah->btcoex_hw.mci`, including `ready`, `bt_state`, `config`, `gpm_addr`, `gpm_buf`, `gpm_len`, `sched_addr`, `gpm_idx`, version fields, WLAN channel payload, and deferred-send flags such as `update_2g5g`, `wlan_channels_update`, `unhalt_bt_gpm`, and `need_flush_btinfo`.
- Message framing uses MCI headers such as `MCI_REMOTE_RESET`, `MCI_REQ_WAKE`, `MCI_SYS_WAKING`, `MCI_SYS_SLEEPING`, `MCI_LNA_TRANS`, `MCI_LNA_TAKE`, and `MCI_GPM`.
- GPM payloads are 16-byte records encoded with `MCI_GPM_SET_TYPE_OPCODE`, `MCI_GPM_SET_CAL_TYPE`, `MCI_GPM_TYPE`, `MCI_GPM_OPCODE`, and recycled with `MCI_GPM_RECYCLE`.
- Coexistence tuning is driven by `mci->config` bitfields such as `ATH_MCI_CONFIG_DISABLE_MCI_CAL`, `ATH_MCI_CONFIG_DISABLE_OSLA`, `ATH_MCI_CONFIG_CONCUR_TX`, antenna architecture bits, and observation/debug bits.

## Control Flow
- Setup starts in `ar9003_mci_setup`, which stores GPM and scheduler DMA addresses/buffers, then calls `ar9003_mci_reset` with interrupts enabled and full-sleep handling.
- `ar9003_mci_reset` programs GPM/scheduler registers, selects chip-specific BT coexistence control values for AR9462/AR9565, configures one-step look-ahead when appropriate, resets MCI TX/RX, initializes the GPM read pointer, enables/blocks LNA updates depending on antenna sharing, prepares observation GPIOs, marks MCI ready, performs the wake handshake through `ar9003_mci_prep_interface`, optionally enables interrupts, and starts AIC normal mode when enabled.
- `ar9003_mci_prep_interface` temporarily disables MCI interrupts, clears raw status, sends remote reset and wake requests, waits for `SYS_WAKING`, sets BT priority suppression defaults, sends `SYS_WAKING`, optionally transfers LNA control for shared PA/LNA 2 GHz paths, clears redundant wake notifications, and restores interrupt enable state.
- Outbound messages flow through `ar9003_mci_send_message`: it verifies MCI mode and optional BT awake state, disables interrupts while waiting if requested, writes payload words, triggers `AR_MCI_COMMAND0`, waits for `SW_MSG_DONE`, and records deferred GPM state when sends fail.
- Inbound interrupts flow through `ar9003_mci_get_isr`, which snapshots `AR_MCI_INTERRUPT_RAW` and `AR_MCI_INTERRUPT_RX_MSG_RAW` into `mci`, saves contention status, clears hardware bits, and raises `ATH9K_INT_MCI`.
- GPM consumption uses `ar9003_mci_get_next_gpm_offset` to advance the software index around the ring, skip reserved entries, convert valid indices to byte offsets, and indicate whether more messages remain.
- Calibration handshakes use `ar9003_mci_init_cal_req`/`ar9003_mci_init_cal_done` for WLAN calibration ownership and `ar9003_mci_start_reset`/`ar9003_mci_end_reset` to coordinate BT calibration and possible recalibration if BT wakes during WLAN calibration.
- Band transitions are tracked by `ar9003_mci_2g5g_changed`, sent via `ar9003_mci_send_2g5g_status`, and applied in `ar9003_mci_2g5g_switch` by toggling BT flags, LNA ownership, SPDT control, OSLA, and `AR_SELFGEN_MASK`.
- `ar9003_mci_state` is the central command/query dispatcher for enable state, GPM offset initialization, last scheduler message offset, remote sleep state, BT wake handling, version/status message sends, RX recovery, AIC calibration commands, and flush/FTP-stomp queries.

## Dependencies
- Includes `hw.h`, `hw-ops.h`, `ar9003_phy.h`, `ar9003_mci.h`, and `ar9003_aic.h`.
- Relies heavily on ath9k register helpers/macros: `REG_READ`, `REG_WRITE`, `REG_SET_BIT`, `REG_CLR_BIT`, `REG_RMW_FIELD`, `REG_READ_FIELD`, `SM`, and `MS`.
- Uses chip revision predicates such as `AR_SREV_9462`, `AR_SREV_9565`, and AIC helpers `ath9k_hw_is_aic_enabled`, `ar9003_aic_start_normal`, `ar9003_aic_calibration`, `ar9003_aic_cal_reset`, and `ar9003_aic_calibration_single`.
- Uses core calibration and channel helpers such as `ath9k_hw_init_cal`, `ath9k_hw_gettsf32`, `IS_CHAN_2GHZ`, and `struct ath9k_hw_cal_data` flags.
- Exported symbols imply consumers outside this file in the ath9k driver core and BT coexistence path.

## Integration Points
- The file integrates with hardware reset, power management, calibration, interrupt handling, AIC, Bluetooth coexistence policy, and channel switching.
- `ar9003_mci_get_isr` feeds the ath9k interrupt path by setting `ATH9K_INT_MCI`; `ar9003_mci_get_interrupt` is the follow-up data retrieval path.
- `ar9003_mci_init_cal_req` and `ar9003_mci_init_cal_done` bracket WLAN calibration when BT coexistence is active.
- `ar9003_mci_start_reset` and `ar9003_mci_end_reset` are reset-path hooks used to avoid conflicts with BT calibration and to rerun WLAN init calibration when BT wakes unexpectedly.
- `ar9003_mci_get_max_txpower` constrains transmit power for concurrent BT/WLAN 2 GHz HT20/HT40 operation when `concur_tx` is set.
- MCI observation GPIO setup exposes MCI/TXRX/BT debug signals through GPIO and PHY/MAC observation mux registers.

## Risks
- MCI sequencing depends on short polling timeouts and raw interrupt acknowledgements; wrong ordering can lose wake, sleep, GPM, or SW-message-done events.
- The GPM ring is manually advanced and recycles entries by writing a reserved marker; stale `gpm_idx` or mismatched hardware write pointers can force BT info flushes or drop state.
- Several functions temporarily disable MCI interrupts while waiting; reentry is mitigated, but missed restoration would break coexistence interrupts.
- The code relies on many chip-specific register layouts and antenna-architecture assumptions; applying the wrong AR9462/AR9565 or shared-PA/LNA path can break RF ownership.
- `ar9003_mci_send_message` queues only recognized COEX GPM side effects on failed sends, so unhandled GPM types may be lost if attempted while MCI is disabled or BT is sleeping.
- Hardware dead reads (`0xdeadbeef`) are checked in several paths but not everywhere; register access during low-power transitions remains a sensitive area.

## Test/Build Signals
- Build coverage requires `CONFIG_ATH9K_BTCOEX_SUPPORT`; many prototypes are stubbed when it is disabled in the companion header.
- Successful compile depends on register definitions from ath9k headers and AIC support symbols.
- Runtime signals include `ath_dbg(..., MCI, ...)` messages for wait timeouts, GPM subtype mismatches, version exchanges, calibration grants/done, GPM pointer mismatches, and RX recovery throttling.
- Useful validation scenarios are MCI setup/cleanup, full sleep/resume, BT wake during WLAN calibration, 2 GHz to 5 GHz transitions, shared PA/LNA operation, AIC-enabled operation, and GPM ring processing under multiple pending messages.
