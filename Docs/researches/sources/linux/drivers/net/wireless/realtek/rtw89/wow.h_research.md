# Research: sources/linux/drivers/net/wireless/realtek/rtw89/wow.h

## Purpose
This header defines WoWLAN constants, security metadata layouts, wake reason enums, firmware cipher IDs, and the public WoW entry points used by rtw89 PM and TX paths.

## Important APIs/Data Structures
Constants define TKIP PN bit fields, IGTK IPN bit fields, key-info validity markers, PTK/GTK symbol bits, and MIC key length. `enum rtw89_wake_reason` maps firmware wake codes to driver/mac80211 wake reports. `enum rtw89_fw_alg` maps WLAN cipher suites to firmware algorithms. Structures include packed `rtw89_cipher_suite`, packed `rtw89_rsn_ie`, `rtw89_cipher_info`, and `rtw89_set_key_info_iter_data`. Inline helpers include `rtw89_wow_get_sec_hdr_len()`, `rtw89_wow_mgd_linked()`, `rtw89_wow_no_link()`, `rtw_wow_has_mgd_features()`, and `rtw89_wow_parse_akm()`.

## Control Flow
The inline `rtw89_wow_parse_akm()` inspects outgoing frames and calls `__rtw89_wow_parse_akm()` only for association requests. PM-enabled builds expose suspend/resume functions; non-PM builds reduce AKM parsing to a no-op and omit suspend/resume declarations.

## Dependencies
The header relies on rtw89 core definitions supplied by including contexts, mac80211 SKB and frame-control helpers, firmware/chip ID concepts, and key/cipher constants from WLAN headers.

## Integration Points
TX paths can call the AKM parser for association frames. PM paths use `rtw89_wow_suspend()` and `rtw89_wow_resume()`. `rtw89_wow_get_sec_hdr_len()` is used where chip-specific WoW security header size affects packet layout.

## Risks
The RSN IE structure is a minimal fixed layout and assumes a simple association request shape when parsing AKM. Security header length logic is chip- and cipher-specific; wrong values would misalign firmware WoW packet handling. PM stubs mean callers must compile-conditionally use suspend/resume.

## Test/Build Signals
Build signals include clean compilation with and without `CONFIG_PM`. Runtime signals are AKM capture on association request, correct wake reason mapping, and security header lengths matching active cipher/chip combinations.
