# Research: sources/linux/drivers/net/wireless/realtek/rtw89/cam.h

## Purpose

`cam.h` is the public interface and firmware command layout definition for rtw89 Content Addressable Memory handling. It defines address CAM and data-control/security CAM H2C payload formats, bitfield masks for encoding those payloads, and function prototypes for CAM allocation, deallocation, key programming, and H2C payload filling.

## Important APIs/Data Structures

- `RTW89_SEC_CAM_LEN` defines the security CAM payload key length used by the implementation.
- `struct rtw89_h2c_addr_cam_v0` and `struct rtw89_h2c_addr_cam` model address CAM H2C entries as packed little-endian words. The latter extends v0 with `w15`.
- `ADDR_CAM_W*` masks describe every address CAM word field: CAM index/offset/length, validity, network type, beacon-hit rules, BB selection, source/target MAC hashes and bytes, BSSID CAM index, MAC ID, port/TSF fields, AID, WoW flags, WAPI flag, security entry mode, key IDs, security entry indices, and update mode.
- `struct rtw89_h2c_dctlinfo_ud_v1`, `_v2`, and `_v3` define three generations of data-control/security update H2C payloads, each with command words and corresponding masks.
- `DCTLINFO_V*` masks encode MAC ID, operation bit, AES IV fields, sequence/AMSDU/checksum fields, VLAN/security fields, security entry validity and indices, and MLD source/target/BSSID addresses.
- Public lifecycle APIs include `rtw89_cam_init()`, `rtw89_cam_deinit()`, `rtw89_cam_init_addr_cam()`, `rtw89_cam_deinit_addr_cam()`, `rtw89_cam_init_bssid_cam()`, and `rtw89_cam_deinit_bssid_cam()`.
- Public payload/key APIs include `rtw89_cam_fill_addr_cam_info()`, `rtw89_cam_fill_bssid_cam_info()`, `rtw89_cam_fill_dctl_sec_cam_info_v1()`, `_v2()`, `_v3()`, `rtw89_cam_sec_key_add()`, `rtw89_cam_sec_key_del()`, `rtw89_cam_reset_keys()`, `rtw89_cam_bssid_changed()`, and `rtw89_cam_attach_link_sec_cam()`.

## Control Flow

This header does not implement logic, but it defines the expected driver flow:

1. A vif link initializes BSSID CAM first and address CAM second through `rtw89_cam_init()`.
2. When role or station state is sent to firmware, callers allocate a versioned H2C structure and fill address/BSSID/security fields using the exported fill helpers.
3. Key add/delete callbacks enter through `rtw89_cam_sec_key_add()` and `rtw89_cam_sec_key_del()`, which update security CAM allocation and then attach or detach entries from address CAM state.
4. Data-control security updates use one of the v1/v2/v3 payload layouts depending on chip/firmware generation.
5. Deinit clears per-link CAM validity and releases bitmap ownership.

## Dependencies

- Includes `core.h`, which defines `struct rtw89_dev`, `struct rtw89_vif_link`, `struct rtw89_sta_link`, `struct rtw89_addr_cam_entry`, `struct rtw89_bssid_cam_entry`, and related enums/constants.
- Uses Linux mac80211 types in prototypes: `struct ieee80211_vif`, `struct ieee80211_sta`, and `struct ieee80211_key_conf`.
- Uses kernel bit macros (`BIT`, `GENMASK`) and little-endian packed fields (`__le32`, `__packed`).
- The word masks are consumed by `cam.c` through helpers such as `le32_encode_bits()`.

## Integration Points

- Firmware command builders use these packed H2C layouts for address CAM and DCTL/security CAM updates.
- mac80211 key management integrates through add/delete/reset APIs that accept mac80211 key, vif, and station objects.
- WoW and MLD support integrate through DCTL v2/v3 fields for AES IV replay state and MLD-level MAC/BSSID addresses.
- Per-chip behavior is selected outside the header but depends on the versioned masks defined here.

## Risks

- The bitfield masks are hardware/firmware ABI. Incorrect masks, word numbering, or version selection will produce malformed H2C commands.
- Multiple payload versions overlap conceptually but differ in field width and placement; using v1/v2/v3 fill functions with the wrong chip generation can corrupt MAC ID or security entry encoding.
- Security CAM arrays are limited by constants such as `RTW89_SEC_CAM_IN_ADDR_CAM`; callers must not assume unlimited key slots.
- Header-level prototypes expose raw pointers to vif/sta/link state, so implementation callers must respect RCU and locking expectations.

## Test/Build Signals

- Compile coverage catches missing core/mac80211 types and duplicate or invalid mask definitions.
- Functional signals include successful association, BSSID match behavior, WoW wake behavior, MLD operation, and hardware crypto installation across WEP/TKIP/CCMP/GCMP/BIP where supported.
- Firmware H2C failures around address CAM, BSSID CAM, or DCTL security updates are strong indicators of ABI mismatch in this header or its fill helpers.
- No standalone tests are defined here; validation requires building rtw89 and exercising mac80211 CAM/key paths on supported chips.
