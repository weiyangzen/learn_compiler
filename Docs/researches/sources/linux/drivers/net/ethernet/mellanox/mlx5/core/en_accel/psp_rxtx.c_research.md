# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en_accel/psp_rxtx.c

## Purpose
`psp_rxtx.c` implements mlx5e PSP packet-level TX and RX handling. It extracts PSP association state, encapsulates TX packets through the PSP core, programs mlx5 WQE metadata/trailer/SWP fields, fixes GSO checksums, and accepts or drops RX packets based on PSP metadata syndromes.

## Important APIs/Data Structures
- `mlx5e_psp_handle_tx_skb()` prepares a PSP TX SKB and fills `struct mlx5e_accel_tx_psp_state`.
- `mlx5e_psp_tx_build_eseg()` writes SWP offsets, PSP key metadata, and trailer insertion flags into the Ethernet segment.
- `mlx5e_psp_handle_tx_wqe()` sets inline trailer byte count.
- `mlx5e_psp_offload_handle_rx_skb()` validates CQE metadata, calls `psp_dev_rcv()`, marks `skb->decrypted`, or frees the SKB.
- Internal helpers `mlx5e_psp_set_state()` and `mlx5e_psp_set_swp()` populate state and checksum/SWP offsets.

## Control Flow
TX processing reads the PSP association under RCU. If none exists, the SKB remains on the normal path. If present, it stores the trailer length, SPI, version, and driver key id, then calls `psp_dev_encapsulate()`. Encapsulation failure drops the SKB and increments `priv->psp->tx_drop`. For GSO, the inner TCP checksum seed is recalculated for IPv4 or IPv6. WQE construction later writes SWP metadata, clears specific SWP offsets as a ConnectX-7 LSO workaround, sets key id in `flow_table_metadata`, requests trailer insertion, and emits the trailer inline segment.

RX processing decodes `ft_metadata`, requires the decrypted syndrome, invokes `psp_dev_rcv()` with device id/generation/ICV stripping, marks successful SKBs decrypted, and consumes failed SKBs.

## Dependencies
The file depends on Linux IP/IPv6/UDP/TCP checksum helpers, SKB tunnel metadata, PSP core APIs (`psp_skb_get_assoc_rcu()`, `psp_dev_encapsulate()`, `psp_dev_rcv()`), mlx5 WQE constants, and `psp.h`/`psp_rxtx.h`.

## Integration Points
TX queue code calls these helpers through `psp_rxtx.h` around WQE construction. RX completion dispatch uses PSP metadata markers set by flow-steering rules in `psp.c`. PSP key ids are installed by `psp.c` association callbacks and stored in association driver data consumed here.

## Risks
The code casts association driver data to a `u32` key id, so `psp.c`'s `assoc_drv_spc` and key storage layout must match. SWP offset logic covers transport, tunnel, and VXLAN-like cases, and wrong offsets can break checksum/LSO offload. RX currently drops any non-decrypted syndrome and has a TODO for software-visible error reporting. The ConnectX-7 workaround intentionally overrides SWP offsets.

## Test/Build Signals
Runtime signals include successful PSP TX encapsulation, TX drop counter increments on PSP output failure, correct GSO checksum behavior for IPv4/IPv6, WQEs carrying key metadata and trailer insertion bits, RX packets marked decrypted after `psp_dev_rcv()`, and drops for auth/frame syndromes.
