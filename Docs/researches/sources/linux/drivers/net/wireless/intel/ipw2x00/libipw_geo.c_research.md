# Research: sources/linux/drivers/net/wireless/intel/ipw2x00/libipw_geo.c

## Purpose
`libipw_geo.c` implements channel and geography helpers for `libipw`. It validates channels, maps between channels and frequencies, stores a regulatory/channel map, and returns channel flags used by scan and association code.

## Important APIs/Data Structures
The file operates on `struct libipw_device`, `struct libipw_geo`, and `struct libipw_channel`. Exported functions are `libipw_is_valid_channel()`, `libipw_channel_to_index()`, `libipw_channel_to_freq()`, `libipw_freq_to_channel()`, `libipw_set_geo()`, `libipw_get_geo()`, `libipw_get_channel_flags()`, and `libipw_get_channel()`. A static `bad_channel` sentinel represents invalid lookups.

## Control Flow
Each lookup first checks that the driver populated at least one channel table. Validation searches 2.4 GHz and/or 5.2 GHz arrays according to `ieee->freq_band`, rejects invalid flags, and rejects B-only channels when current mode includes G. Index and frequency helpers linearly scan the selected arrays. `libipw_set_geo()` copies the supplied geography name and channel arrays into the device, and `libipw_get_channel()` returns either a table entry or `bad_channel`.

## Dependencies
This file depends on `libipw.h`, kernel networking headers, and the driver's responsibility to initialize `ieee->geo`, `ieee->freq_band`, and `ieee->mode` before use.

## Integration Points
`libipw_wx.c` uses channel-to-frequency and channel flags when formatting scan results. RX management parsing records channels in `struct libipw_network`; later scan display and association logic rely on these helpers. Driver code uses `libipw_set_geo()` after reading EEPROM/regulatory information.

## Risks
The code uses `channel <= LIBIPW_24GHZ_CHANNELS` to select 2.4 GHz versus 5 GHz storage after index lookup; unusual channel numbering or mixed maps must stay consistent with this assumption. `libipw_channel_to_freq()` calls `libipw_get_channel()` and then dereferences the result, relying on the sentinel to be non-null. Missing geo initialization causes all helpers to return invalid results.

## Test/Build Signals
Build signal is successful symbol export. Runtime signals include correct scan frequencies, valid/invalid channel enforcement, proper DFS/invalid flag display, successful channel mapping for both 2.4 GHz and 5 GHz adapters, and no association attempts on channels marked invalid.
