# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192de/fw.h

## Purpose
This header declares PCI RTL8192DE firmware entry points.

## Important APIs/Data Structures
It declares `rtl92d_download_fw` and `rtl92d_set_fw_rsvdpagepkt`. The include guard uses RTL92D firmware naming.

## Control Flow
The header has no executable logic. Implemented control flow lives in `fw.c`.

## Dependencies
It requires `struct ieee80211_hw` and `bool` from kernel/rtlwifi headers.

## Integration Points
`rtl8192de/hw.c` calls firmware download during hardware initialization and reserved-page setup during join-BSS handling through `set_hw_reg`.

## Risks
The `b_dl_finished` parameter name in the declaration differs from the implementation's local naming but has no ABI effect. Prototype drift would break hardware init or join-BSS firmware reporting.

## Test/Build Signals
Successful compilation of `hw.c` and `fw.c` validates the header. Runtime validation is successful firmware loading and reserved-page H2C setup.
