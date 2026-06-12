# Research: sources/linux/drivers/net/wireless/ath/ath9k/mci.h

## Purpose

`mci.h` defines the ath9k software contract for MCI WLAN/Bluetooth coexistence. It provides constants, bitmap/profile accounting macros, profile and buffer structures, and exported prototypes or no-op stubs depending on BT coexistence build configuration.

## Important APIs and Data Structures

- Buffer constants define scheduler and GPM buffer sizes: `ATH_MCI_SCHED_BUF_SIZE`, `ATH_MCI_GPM_MAX_ENTRY`, and `ATH_MCI_GPM_BUF_SIZE`.
- Coexistence tuning constants include default BT period, BDR duty-cycle increment, max duty cycle, default aggregation limit, max profile counts, priority thresholds, BT channel count, and concurrent TX hysteresis count.
- `MCI_GPM_SET_CHANNEL_BIT()` and `MCI_GPM_CLR_CHANNEL_BIT()` manipulate BT channel map bits in GPM payload layout.
- `INC_PROF()`, `DEC_PROF()`, and `NUM_PROF()` maintain profile counters by MCI profile type.
- `struct ath_mci_profile_info` stores a BT profile record and list node.
- `struct ath_mci_profile_status` stores critical/link status updates.
- `struct ath_mci_profile` stores active profile list, status bitmap, aggregation limit, profile counters, and voice priority.
- `struct ath_mci_buf` and `struct ath_mci_coex` describe coherent MCI scheduler/GPM buffers.

## Control Flow

The header has conditional control through `CONFIG_ATH9K_BTCOEX_SUPPORT`. When BT coexistence is enabled, `ath_mci_enable()`, `ath9k_mci_update_wlan_channels()`, and `ath9k_mci_set_txpower()` are declared for `mci.c`. Otherwise, inline no-op implementations preserve call sites without runtime behavior. The profile macros encode the counter update path used by add/delete/flush processing in `mci.c`.

## Dependencies

The file includes `ar9003_mci.h` for hardware message offsets, profile type constants, and MCI protocol helpers. It requires common kernel types such as `list_head`, bitmap declarations, `dma_addr_t`, and `bool` from surrounding ath9k includes.

## Integration Points

- `mci.c` implements the declared functions and uses all profile/buffer structures.
- `main.c`, `init.c`, and channel/power paths can call the MCI APIs while remaining build-compatible when BTCOEX support is disabled.
- The channel bitmap macros depend on AR9003 GPM payload offsets and are used when sending WLAN channel maps to BT.
- `struct ath_mci_profile` lives inside ath9k BT coexistence state.

## Risks

- The profile counter macros decrement without internal underflow checks and assume callers maintain balanced profile lifecycle.
- Channel bit macros perform byte-level pointer arithmetic against GPM payload offsets; layout changes in AR9003 MCI definitions must stay synchronized.
- No-op stubs hide BTCOEX behavior at compile time; callers must not rely on side effects when the feature is disabled.
- Structure fields copied from wire payloads must remain compatible with `mci.c` fixed-size copies.

## Test and Build Signals

Build signals include successful compilation with and without `CONFIG_ATH9K_BTCOEX_SUPPORT`. Runtime validation with BTCOEX enabled is covered through `mci.c`: profile counters change correctly, channel maps are sent, MCI setup succeeds, and calls compiled as no-ops do not break non-BTCOEX builds.
