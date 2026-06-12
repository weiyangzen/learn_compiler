# Research: sources/linux/drivers/net/wireless/realtek/rtw89/cam.c

## Purpose

`cam.c` implements rtw89 CAM lifecycle and security-key programming. It allocates address, BSSID, and security CAM slots from per-device bitmaps; converts mac80211 key material into firmware H2C security commands; attaches security CAM entries to address CAM entries; and fills versioned address/BSSID/DCTL command structures for firmware role updates.

## Important APIs/Data Structures

- Security command helpers:
  - `rtw89_cam_get_sec_key_cmd()` allocates an H2C skb, packs a 128-bit half of the key into four little-endian words, and fills security CAM command fields.
  - `rtw89_cam_send_sec_key_cmd()` sends the base security key command and, for 256-bit keys, sends a second extended-key command.
- Slot allocation helpers:
  - `rtw89_cam_get_avail_sec_cam()` uses `cam_info->sec_cam_map`, allocating one entry for normal keys or two adjacent entries for extended keys.
  - `rtw89_cam_get_avail_addr_cam()` and `rtw89_cam_get_avail_bssid_cam()` allocate address/BSSID CAM entries from chip-sized bitmaps.
- Security attachment:
  - `rtw89_cam_get_addr_cam_key_idx()` maps pairwise, group, and BIP keys into address CAM security-entry slots according to `sec_ent_mode`.
  - `__rtw89_cam_attach_sec_cam()` writes key ID and security CAM index into an address CAM entry, then updates DCTL CAM and address CAM firmware state.
  - `__rtw89_cam_detach_sec_cam()` clears matching address CAM slots and optionally informs firmware.
  - `rtw89_cam_attach_sec_cam()` and `rtw89_cam_detach_sec_cam()` handle MLD/non-MLD link fan-out.
- Public key APIs:
  - `rtw89_cam_sec_key_add()` maps mac80211 ciphers to rtw89 hardware key types and flags.
  - `rtw89_cam_sec_key_del()` detaches and releases security CAM entries.
  - `rtw89_cam_reset_keys()` iterates mac80211 keys under RCU and deletes them without firmware notification.
- CAM lifecycle:
  - `rtw89_cam_init_bssid_cam()`, `rtw89_cam_init_addr_cam()`, and `rtw89_cam_init()` initialize per-link CAM state.
  - `rtw89_cam_deinit_addr_cam()`, `rtw89_cam_deinit_bssid_cam()`, and `rtw89_cam_deinit()` clear valid flags and bitmap ownership.
- H2C fill helpers:
  - `rtw89_cam_fill_bssid_cam_info()` writes BSSID CAM fields including BSS color and transmitted/nontransmitted BSSID mask choice.
  - `rtw89_cam_fill_addr_cam_info()` writes address CAM identity, hash, MAC ID, port/TSF, AID, WoW, WAPI, and security-entry fields.
  - `rtw89_cam_fill_dctl_sec_cam_info_v1()`, `_v2()`, and `_v3()` write security DCTL updates, WoW PTK IV state, and MLD addresses for newer formats.

## Control Flow

Typical initialization starts with `rtw89_cam_init()`, which initializes BSSID CAM from the link BSSID and then address CAM bound to that BSSID CAM index. Address CAM entry size is chip-specific: older 8852/8851 variants use the full size, while other chips use the short size.

Key installation flows through `rtw89_cam_sec_key_add()`. It rejects unsupported MLD broadcast/multicast crypto when the chip lacks hardware support, maps the cipher to a hardware key type, sets mac80211 offload flags such as generated MMIC, software management TX, or generated IV, and calls `rtw89_cam_sec_key_install()`. Installation validates key length, reserves security CAM bitmap slots, allocates `struct rtw89_sec_cam_entry`, sends H2C key material, and attaches the entry to address CAM state. On any failure it clears the entry pointer, frees memory, and releases reserved bitmap bits.

Key deletion flows through `rtw89_cam_sec_key_del()`. It looks up `key->hw_key_idx`, detaches the security CAM from every relevant link/address CAM, clears the security CAM bitmap bits, and frees the entry. It relies on clearing address CAM valid bits rather than sending a second security-key H2C delete.

Address/BSSID command filling is a snapshot operation. It uses RCU to read mac80211 BSS or station link data, computes source/target MAC hashes after any configured address mask, chooses station target MAC vs BSSID target MAC, and encodes all fields into little-endian words. DCTL v2/v3 add MLD identity encoding when the vif or station is MLD.

## Dependencies

- Includes `cam.h`, `debug.h`, `fw.h`, `mac.h`, and `ps.h`.
- Depends on firmware command helpers: `rtw89_fw_h2c_alloc_skb_with_hdr()`, `rtw89_h2c_pkt_set_hdr()`, `rtw89_h2c_tx()`, `rtw89_fw_h2c_cam()`, and firmware security field setters.
- Depends on chip operation wrappers such as `rtw89_chip_h2c_dctl_sec_cam()`.
- Uses mac80211 key/vif/sta/link APIs and constants: cipher suite IDs, key flags, `ieee80211_iter_keys_rcu()`, MLD helpers, AID fields, and RCU dereference helpers.
- Uses core rtw89 state: `rtwdev->chip`, `rtwdev->cam_info`, `rtwdev->wow`, vif/station link CAM members, MAC IDs, ports, net types, and per-station pairwise security CAM maps.

## Integration Points

- mac80211 key callbacks integrate through `rtw89_cam_sec_key_add()` and `rtw89_cam_sec_key_del()`.
- Firmware role update paths consume `rtw89_cam_fill_addr_cam_info()`, `rtw89_cam_fill_bssid_cam_info()`, and the DCTL fill helpers before sending CAM H2Cs.
- WoW integrates through DCTL PTK IV/key index fields and address CAM WoW pattern/unicast/magic bits.
- MLD/MLO support integrates through per-link fan-out for keys and through v2/v3 MLD source/target/BSSID fields.
- Power management integrates indirectly because WEP key add calls `rtw89_leave_ips_by_hwflags()` and key paths may require firmware interaction.

## Risks

- Extended keys require two adjacent security CAM slots. Fragmented `sec_cam_map` can fail even when total free entries are available.
- Error handling after `rtw89_fw_h2c_cam()` clears only the newly selected address CAM key bit; earlier DCTL state may already have been sent, so recovery depends on later updates.
- WEP switches address CAM security entry mode to all-unicast, which changes slot allocation semantics for the whole address CAM entry.
- MLD pairwise keys with `key->link_id < 0` are attached to every station link; partial failure can leave earlier links programmed unless higher-level recovery removes the key.
- DCTL v1/v2/v3 field layouts differ substantially. Choosing the wrong fill helper for a chip generation can break MAC ID width, security entry index width, or MLD address programming.
- RCU sections protect mac80211 pointer reads, but callers still need the expected driver serialization around CAM bitmap and per-link CAM mutation.

## Test/Build Signals

- Build signals include successful compilation against `cam.h` masks, firmware command setters, and mac80211 key APIs.
- Runtime success signals include clean H2C key send, DCTL security update, and address CAM update logs during key installation/removal.
- Crypto coverage should include WEP40/WEP104, TKIP on chips with `hw_tkip_crypto`, CCMP/CCMP-256, GCMP/GCMP-256, and AES-CMAC BIP.
- MLD coverage should include pairwise link-specific keys, MLD pairwise keys, and broadcast/multicast key rejection on chips without `hw_mlo_bmc_crypto`.
- Regression symptoms include `-EBUSY` CAM allocation failures, firmware H2C errors, broken association/AID matching, WoW replay/IV issues, and inability to decrypt traffic after rekey.
