# Research: sources/linux/drivers/net/wireless/ralink/rt2x00/rt2x00crypto.c

## Purpose
`rt2x00crypto.c` implements generic hardware-crypto descriptor support and frame IV/ICV/MMIC manipulation for rt2x00 devices. It translates mac80211 key configuration into rt2x00 cipher metadata and adjusts skb contents when hardware strips or generates crypto fields.

## Important APIs/Data Structures
Functions include `rt2x00crypto_key_to_cipher()`, `rt2x00crypto_create_tx_descriptor()`, `rt2x00crypto_tx_overhead()`, `rt2x00crypto_tx_copy_iv()`, `rt2x00crypto_tx_remove_iv()`, `rt2x00crypto_tx_insert_iv()`, and `rt2x00crypto_rx_insert_iv()`. It uses `struct ieee80211_key_conf`, `struct txentry_desc`, `struct rxdone_entry_desc`, and `struct skb_frame_desc`.

## Control Flow
TX descriptor creation exits unless hardware crypto and a hardware key are present. It sets encryption flags, cipher, pairwise flag, key index, IV offset/length, and whether hardware must generate IV or MMIC. TX overhead adds ICV, IV, and TKIP MMIC lengths when mac80211 will not generate them. TX remove/insert helpers preserve IV data in skb private descriptor storage while making the frame layout acceptable to hardware and restoring it for mac80211 TX status. RX insertion reconstructs stripped IV/EIV/ICV fields based on cipher type, accounting for L2 padding and alignment.

## Dependencies
The file depends on mac80211 cipher constants and key flags, rt2x00 descriptor flags, skb manipulation helpers, alignment helpers, and cipher/status enums defined in local queue/register headers.

## Integration Points
TX queue construction calls these helpers before descriptor submission. RX done processing calls `rt2x00crypto_rx_insert_iv()` when hardware supplied stripped crypto metadata. TX done processing calls `rt2x00crypto_tx_insert_iv()` before returning frames to mac80211. Debug crypto counters consume RX cipher status downstream.

## Risks
Frame layout manipulation is sensitive to header length, alignment, and cipher-specific IV/ICV sizes. Incorrect IV strip/restore behavior can break mac80211 status processing or security replay state. AES ICV handling copies only four bytes into an eight-byte space by design, relying on mac80211 stripping behavior. Unsupported cipher types fall back silently to no insertion.

## Test/Build Signals
Build with `CONFIG_RT2X00_LIB_CRYPTO`. Runtime signals include WEP/TKIP/CCMP TX with hardware keys, RX decryption status propagation, MMIC error reporting, no skb corruption under L2PAD/no-L2PAD paths, and mac80211 seeing expected IV/ICV layout after TX completion.
