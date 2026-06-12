# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt76_connac3_mac.c

## Purpose
`mt76_connac3_mac.c` implements Connac3 HE and EHT radiotap decoding helpers. It converts hardware RX vector fields into mac80211 radiotap HE, HE-MU, EHT, and EHT-USIG metadata by pushing radiotap structures/TLVs into skb headroom and updating `mt76_rx_status`.

## Important APIs/Data Structures
- `mt76_connac3_mac_decode_he_radiotap()` decodes HE SU, EXT-SU, MU, and trigger-based modes.
- `mt76_connac3_mac_decode_eht_radiotap()` emits EHT and EHT-USIG radiotap TLVs.
- `mt76_connac3_mac_decode_he_radiotap_ru()` maps hardware RU allocation values to nl80211 HE RU sizes and offsets.
- `mt76_connac3_mac_decode_he_mu_radiotap()` pushes `struct ieee80211_radiotap_he_mu` metadata for HE MU frames.
- `mt76_connac3_mac_radiotap_push_tlv()` pushes typed radiotap TLV storage and zeroes its payload.
- Local `HE_BITS`, `EHT_BITS`, `HE_PREP`, `EHT_PREP`, and `MU_PREP` helpers encode hardware fields into radiotap bitfields.

## Control Flow
HE decode marks `RX_FLAG_RADIOTAP_HE`, pushes a known-field HE structure, fills common fields such as BSS color, LDPC extra symbol, spatial reuse, PE disambiguity, LTF size, TXBF, TXOP, and Doppler, then switches on PHY mode to fill format-specific data. MU and trigger modes call the RU decoder; MU also pushes HE-MU radiotap data.

EHT decode first validates that the skb MAC header is at the skb data pointer, because it needs to push TLVs at the top of the MAC header. It pushes an EHT TLV and an EHT-USIG TLV, marks `RX_FLAG_RADIOTAP_TLV_AT_END`, fills known flags, GI/LTF/NSS/MCS/coding/beamforming/user fields, optionally fills MU STA id, and fills USIG common fields such as PHY version, bandwidth, UL/DL, BSS color, and TXOP.

## Dependencies
- Includes `mt76_connac.h`, `mt76_connac3_mac.h`, and `dma.h`.
- Depends on mac80211 radiotap structures and `struct mt76_rx_status` stored in `skb->cb`.
- Consumes Connac3 RX vector masks from `mt76_connac3_mac.h`.

## Integration Points
- Declared in `mt76_connac.h` for use by Connac3 RX paths in chip-specific drivers.
- Packet capture tools consume the radiotap metadata produced here.
- RX status fields such as `rate_idx`, `bw`, `he_dcm`, `eht.gi`, and `nss` must already be filled before these helpers run.

## Risks
- `skb_push()` requires enough headroom; callers must reserve it before decode.
- EHT decode returns early if the MAC header position is not exactly expected, silently omitting EHT radiotap.
- RU allocation tables are hard-coded; new PHY encodings require updates.
- `status->nss - 1` assumes NSS is nonzero; callers must initialize it correctly.

## Test/Build Signals
- Build requires kernel radiotap EHT definitions.
- Monitor-mode packet captures should show HE/HE-MU/EHT metadata matching hardware RX vectors.
- Tests should cover HE SU, EXT-SU, MU, TB, and EHT MU/non-MU paths with 20/40/80+ MHz bandwidth.
