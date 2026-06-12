# Research: sources/linux/drivers/net/wireless/ath/ath9k/ar9003_mci.h

## Purpose
`ar9003_mci.h` defines the AR9003 MCI Bluetooth coexistence protocol constants, payload layouts, state-command enums, GPM helper macros, antenna/configuration flags, and public function prototypes used by the MCI implementation and ath9k core.

## Important APIs/Data Structures
- Configuration flags include `ATH_MCI_CONFIG_CONCUR_TX`, observation selection bits, `ATH_MCI_CONFIG_DISABLE_MCI_CAL`, `ATH_MCI_CONFIG_DISABLE_OSLA`, `ATH_MCI_CONFIG_DISABLE_FTP_STOMP`, `ATH_MCI_CONFIG_DISABLE_AGGR_THRESH`, `ATH_MCI_CONFIG_DISABLE_AIC`, `ATH_MCI_CONFIG_DISABLE_MCI`, antenna architecture fields, and debug bits.
- BT MCI flag masks include default 2 GHz/5 GHz flag sets and toggle masks for correlation/header/payload/MCI-mode behavior.
- Message headers are enumerated in `enum mci_message_header`, covering LNA messages, contention messages, scheduler info, CPU interrupt, wake/sleep, GPM, debug, and remote reset.
- GPM/COEX payload byte offsets define a packed 16-byte message format for version, status query, halt/unhalt, WLAN channel map, BT profile/status info, and BT flag update messages.
- `enum mci_gpm_subtype` covers BT/WLAN calibration request/grant/done subtypes and COEX agent messages.
- `enum mci_bt_state` and `enum mci_ps_state` define local software state for remote BT sleep/awake/calibration and WLAN power-save integration.
- `enum mci_state_type` defines the command/query selector used by `ar9003_mci_state`.
- Exported prototypes expose the MCI driver-core API and conditionally expose ath9k hardware hooks when `CONFIG_ATH9K_BTCOEX_SUPPORT` is enabled.

## Control Flow
- Callers use `ar9003_mci_setup` to initialize hardware resources, then interact through `ar9003_mci_send_message`, `ar9003_mci_state`, interrupt retrieval, and channel/status helpers.
- GPM payload construction uses `MCI_GPM_SET_TYPE_OPCODE` for COEX agent messages and `MCI_GPM_SET_CAL_TYPE` for calibration messages.
- GPM parsing uses `MCI_GPM_TYPE`, `MCI_GPM_OPCODE`, and `MCI_GPM_IS_CAL_TYPE`; consumed messages are invalidated with `MCI_GPM_RECYCLE`.
- Build-time control flow is explicit: with BT coexistence support disabled, ath9k-facing MCI functions become no-op or false/zero-return inline stubs.

## Dependencies
- The header assumes common bit helpers such as `BIT`, `MS`, and integer types from surrounding kernel/ath9k includes.
- It depends on `struct ath_hw`, `struct ath9k_channel`, `struct ath9k_hw_cal_data`, and `enum ath9k_int` declarations being visible before or through including ath9k headers.
- The implementation in `ar9003_mci.c` depends directly on the exact byte offsets and masks declared here.

## Integration Points
- This header is the contract between `ar9003_mci.c`, ath9k reset/calibration/power paths, interrupt handling, and WoW power-save logic.
- `ar9003_wow.c` uses `ar9003_mci_state` with MCI power-save state selectors.
- Calibration integration uses `ar9003_mci_init_cal_req`, `ar9003_mci_init_cal_done`, `ar9003_mci_start_reset`, and `ar9003_mci_end_reset`.
- Interrupt integration uses `ar9003_mci_get_isr` and `ar9003_mci_get_interrupt`.
- Channel/BT information integration uses `ar9003_mci_2g5g_switch`, `ar9003_mci_send_wlan_channels`, and `ar9003_mci_get_max_txpower`.

## Risks
- Packed GPM byte offsets are manually maintained; changing one offset or message definition can silently corrupt cross-chip WLAN/BT communication.
- The no-op stubs must match the real prototypes exactly; signature drift can create build differences between BTCOEX and non-BTCOEX configurations.
- Several enum values appear broader than the implemented `ar9003_mci_state` switch, so callers must not assume every `mci_state_type` selector has behavior in this implementation.
- Antenna architecture macros depend on `mci->config` encoding and shared PA/LNA interpretations; wrong EEPROM/config values would drive incorrect coexistence behavior.

## Test/Build Signals
- Compile both with and without `CONFIG_ATH9K_BTCOEX_SUPPORT` to validate the real and stubbed API surfaces.
- The header has no standalone runtime signals; validation comes from MCI handshake, calibration, channel switch, and WoW code paths that consume its constants.
- MCI GPM interoperability tests should verify version exchange, status query, WLAN channel map, halt/unhalt, BT flag updates, and calibration request/grant/done payloads.
