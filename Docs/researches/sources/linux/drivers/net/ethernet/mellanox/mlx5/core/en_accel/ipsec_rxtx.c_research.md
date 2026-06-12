# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en_accel/ipsec_rxtx.c

## Purpose

This file implements the mlx5e IPsec packet data-path helpers for TX WQE preparation and RX SKB completion. It removes software ESP trailers when hardware will insert them, sets IV sequence numbers, programs SWP/checksum metadata, and maps RX metadata back to XFRM state.

## Important APIs/Data Structures

- `mlx5e_ipsec_handle_tx_skb` validates the SKB security path, removes trailers for non-GSO packets, sets the ESP IV, and fills `struct mlx5e_accel_tx_ipsec_state`.
- `mlx5e_ipsec_tx_build_eseg` writes IPsec metadata, trailer insertion flags, and software parser offsets into the WQE Ethernet segment.
- `mlx5e_ipsec_handle_tx_wqe` writes ESP trailer bytes into an inline segment.
- `mlx5e_ipsec_set_iv` and `mlx5e_ipsec_set_iv_esn` store the sequence number in the ESP IV field.
- `mlx5e_ipsec_offload_handle_rx_skb` attaches the offloaded XFRM state to the received SKB based on hardware metadata.
- `mlx5_esw_ipsec_rx_make_metadata` converts eswitch RX ids into IPsec metadata for uplink representor handling.

## Control Flow

On TX, the acceleration shim calls `mlx5e_ipsec_handle_tx_skb`. The function requires exactly one security-path state, a valid offload handle, and IPv4 or IPv6 protocol; it trims the existing trailer when needed, sets IV bytes, and records padding/auth trailer lengths. WQE building then marks the eseg for IPsec, sets trailer association based on transport/tunnel and ESP-in-UDP placement, and fills the inline trailer. On RX, CQE metadata is parsed to get the SA handle, the SA is looked up in the IPsec SADB xarray, and the SKB secpath and `xfrm_offload` status are marked as successfully decrypted.

## Dependencies

The file depends on Linux XFRM, ESP, crypto AEAD APIs, SKB secpath helpers, mlx5e TX WQE layouts, shared IPsec structures, and eswitch IPsec lookup helpers.

## Integration Points

It is called by `en_accel.h` during TX begin, eseg build, and finish phases, and by the RX path when CQE metadata indicates an IPsec flow. It updates IPsec software drop counters in `priv->ipsec->sw_stats`.

## Risks

Only one bundled XFRM state is supported; bundles are dropped. Trailer trimming must preserve IP header lengths and checksums. ESN sequence handling has a GSO rollover corner case around `MLX5E_IPSEC_ESN_SCOPE_MID`. RX metadata lookup failures must reset secpath to avoid downstream XFRM dereferences of invalid state.

## Test/Build Signals

Runtime signals include TX success for offloaded IPv4/IPv6 ESP, trailer insertion on hardware, expected drops and counters for missing state or invalid protocol, RX SKBs carrying `CRYPTO_DONE` and `CRYPTO_SUCCESS`, and correct ESN IV values around rollover.
