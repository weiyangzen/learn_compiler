# Research: sources/linux/drivers/net/wireless/intel/ipw2x00/libipw_wx.c

## Purpose
`libipw_wx.c` implements legacy Wireless Extensions helpers for scan result formatting and encryption configuration. It translates cached `libipw_network` entries to ioctl event streams and maps WEP/TKIP/CCMP encode requests into `libipw_security` and host crypto contexts.

## Important APIs/Data Structures
Exported APIs are `libipw_wx_get_scan()`, `libipw_wx_set_encode()`, `libipw_wx_get_encode()`, `libipw_wx_set_encodeext()`, and `libipw_wx_get_encodeext()`. Internal helpers are `elapsed_jiffies_msecs()` and `libipw_translate_scan()`. Important data structures include `struct libipw_device`, `struct libipw_network`, `struct libipw_security`, `struct libipw_crypt_data`, `struct iw_event`, and `struct iw_encode_ext`.

## Control Flow
Scan retrieval locks the network list, skips aged entries, and streams AP address, ESSID, mode, frequency, encryption capability, rates, quality, WPA/RSN IEs, age, and channel flags to the user buffer. Legacy encode set/get manages WEP keys, default TX key, open/shared authentication, and security level. Encode-ext validates key index and group/unicast semantics, maps WEXT algorithms to `"WEP"`, `"TKIP"`, or `"CCMP"`, loads modules on demand, creates/replaces crypto contexts, sets keys and RX sequences, updates active key and `libipw_security`, and calls the driver's `set_security()` callback.

## Dependencies
This file depends on Wireless Extensions stream helpers, kernel module autoloading via `request_module()`, `libipw` crypto registry APIs, jiffies, netdevice state, and driver security callbacks.

## Integration Points
Driver ioctl handlers call these helpers. `libipw_rx.c` populates `network_list` consumed by scan output. `libipw_crypto.c` and algorithm modules supply crypto ops selected here. `libipw_tx.c` and `libipw_rx.c` later consume the configured `crypt_info` and `sec` state. Hardware drivers receive security changes via `ieee->set_security`.

## Risks
Wireless Extensions buffers are length-limited; scan output can return `-E2BIG` with many networks. Some IE formatting uses stack buffers sized by `MAX_WPA_IE_LEN`. Security state must remain consistent between host crypto contexts and hardware `set_security()` callbacks, especially when host crypto is skipped. Legacy WEP path pads short keys to 5 or 13 bytes. Group-key and unicast-key validation is narrow and infra-mode oriented.

## Test/Build Signals
Runtime signals include correct `iwlist scan` output, WPA/RSN IE visibility, scan aging behavior, WEP key set/get through `SIOCSIWENCODE`, WPA/TKIP/CCMP key installation through encode-ext, module autoload success, and matching hardware security programming callbacks.
