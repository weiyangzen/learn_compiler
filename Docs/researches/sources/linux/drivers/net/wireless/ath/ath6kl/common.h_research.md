# Research: sources/linux/drivers/net/wireless/ath/ath6kl/common.h

## Purpose
This header defines common ath6kl constants, frame-size calculations, LLC/SNAP encapsulation layout, crypto type bitmasks, forward declarations, and a shared buffer-allocation prototype.

## Important APIs/Data Structures
- `ATH6KL_MAX_IE` bounds firmware/application information element payload length.
- `ath6kl_printk()` is the shared formatted logging entry point.
- `ATH6KL_ABI_VERSION` documents the host/firmware ABI version.
- Signal quality metric enum values identify SNR, RSSI, and all metrics.
- `WMI_MAX_TX_DATA_FRAME_LENGTH` and `WMI_MAX_AMSDU_RX_DATA_FRAME_LENGTH` compute data-path frame buffer maxima including WMI, Ethernet, and LLC/SNAP headers.
- `EPPING_ALIGNMENT_PAD` computes padding needed to align HTC frame headers.
- `struct ath6kl_llc_snap_hdr` models the packed LLC/SNAP header used in data encapsulation.
- `enum ath6kl_crypto_type` maps driver/firmware crypto bit values for none, WEP, TKIP, AES, and WAPI.
- `ath6kl_buf_alloc()` declares a shared SKB allocation helper.

## Control Flow
The header has no runtime control flow. Its constants and structs are included by data path, WMI, cfg80211, and core files to size buffers, encode crypto selections, and share common type declarations.

## Dependencies
It depends on Linux netdevice definitions and on external definitions of `struct wmi_data_hdr`, `struct ethhdr`, and `struct htc_frame_hdr` where size macros are evaluated. It forward-declares ath6kl/HTC types to avoid pulling in heavier headers.

## Integration Points
- Used by cfg80211 cipher mapping and WMI command construction through `enum ath6kl_crypto_type`.
- Used by TX/RX buffer sizing paths to account for WMI/Ethernet/LLC/HTC overhead.
- ABI versioning ties host expectations to firmware interface compatibility.
- The LLC/SNAP header layout is part of data frame encapsulation and decapsulation.

## Risks
- Frame-size macros can become wrong if WMI, HTC, Ethernet, or LLC/SNAP header definitions change.
- Crypto enum values are firmware-facing bitmasks; changing them breaks WMI command interpretation.
- ABI version changes must be coordinated with firmware and all host-side assumptions.
- Packed LLC/SNAP layout is wire-format sensitive.

## Test/Build Signals
- Compile coverage catches missing dependent struct definitions in users of the size macros.
- Runtime signals include successful large TX frames, AMSDU RX handling, correct encryption mode selection, and no buffer overrun/underrun issues in data path.
