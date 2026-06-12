# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/cam.c

## Purpose

This file manages rtlwifi hardware security CAM programming. It resets software security state, programs encryption keys and MAC addresses into CAM entries, invalidates or clears CAM slots, tracks per-station CAM allocation, and exports the CAM helpers for chipset modules.

## Important APIs/Data Structures

- `rtl_cam_reset_sec_info()` clears `rtlpriv->sec` encryption algorithms, key buffers, key lengths, and pairwise key pointer.
- `rtl_cam_program_entry()` is the internal writer that emits one CAM entry's eight dwords through `WCAMI` and `RWCAM`.
- `rtl_cam_add_one_entry()` builds the CAM config word from key index, encryption algorithm, and default-key mode, then programs the entry.
- `rtl_cam_delete_one_entry()`, `rtl_cam_reset_all_entry()`, `rtl_cam_mark_invalid()`, and `rtl_cam_empty_entry()` clear or invalidate CAM entries.
- `rtl_cam_get_free_entry()` and `rtl_cam_del_entry()` maintain `rtlpriv->sec.hwsec_cam_bitmap` and `hwsec_cam_sta_addr[]` for station entries starting at index 4.

## Control Flow

- Adding a key validates that `ul_key_id` is not `TOTAL_CAM_ENTRY`, computes `CFG_VALID | enc_alg << 2` plus key ID when not using a default key, and writes the CAM entry from content slot 7 down to slot 0.
- Slot 0 contains the config word and the first two MAC bytes; slot 1 contains the remaining MAC bytes; slots 2 through 5 contain the 128-bit key; slots 6 and 7 are reserved/zero-derived based on key indexing.
- Delete writes zero to the first content word for the selected key ID. Reset-all writes the CAM poll and clear command bits to `RWCAM`.
- Mark-invalid and empty-entry choose a hardware encryption algorithm mapping from `pairwise_enc_algorithm`, then write valid/config content and zeros across the target slot.
- Free-entry allocation first returns an existing station CAM entry if the MAC is already tracked, then finds an unused bitmap bit from entries 4 through `TOTAL_CAM_ENTRY - 1`, marks it, and stores the MAC.

## Dependencies

- Includes `wifi.h`, `cam.h`, and `<linux/export.h>`.
- Uses `struct rtl_priv`, `rtl_priv(hw)`, `rtlpriv->sec`, `rtlpriv->cfg->maps`, and register helpers `rtl_write_dword()`.
- Depends on security constants such as `NO_ENCRYPTION`, `WEP40_ENCRYPTION`, `WEP104_ENCRYPTION`, `TKIP_ENCRYPTION`, `AESCCMP_ENCRYPTION`, `KEY_BUF_SIZE`, `MAX_KEY_LEN`, and `TOTAL_CAM_ENTRY`.
- Uses kernel/ethernet helpers such as `ether_addr_equal_unaligned()`, `is_zero_ether_addr()`, and `eth_zero_addr()`.

## Integration Points

- Exported symbols are used by rtlwifi chip drivers when mac80211 installs or removes encryption keys.
- Hardware register addresses are indirected through `rtlpriv->cfg->maps[WCAMI]`, `RWCAM`, and security CAM algorithm map entries, allowing chip-specific register maps.
- The per-station CAM allocator integrates software bookkeeping with hardware CAM entry programming, reserving lower entries for default/pairwise conventions.

## Risks

- `rtl_cam_program_entry()` assumes `key_cont_128` has at least 16 bytes and `mac_addr` has six bytes; no local validation is performed.
- `rtl_cam_add_one_entry()` validates `ul_key_id` but not `ul_entry_idx`; a bad entry index can target an invalid CAM location.
- `rtl_cam_delete_one_entry()` ignores `mac_addr` and uses `ul_key_id` as the CAM entry selector, which may not match station-entry allocation in all call paths.
- Bitmap updates in `rtl_cam_get_free_entry()` and `rtl_cam_del_entry()` are not locally locked, so callers must serialize CAM allocation/removal.
- `rtl_cam_get_free_entry()` logs free entry allocation with `pr_err`, which can look like an error on normal allocation.

## Test/Build Signals

- Build signal: all exported CAM symbols must resolve for rtlwifi modules and match prototypes in `cam.h`.
- Runtime signal: key installation should produce writes to `WCAMI` and `RWCAM`, with debug output showing the key ID, config word, and CAM command.
- Behavioral signal: repeated station key installs for the same MAC should return the same CAM entry, while deletion should clear the bitmap and stored MAC.
- Failure signal: encryption failures, association drops after key install, or CAM entry exhaustion returning `TOTAL_CAM_ENTRY` indicate programming or bookkeeping issues.
