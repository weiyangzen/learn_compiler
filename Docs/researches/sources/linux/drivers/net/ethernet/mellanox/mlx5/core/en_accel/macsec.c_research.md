# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en_accel/macsec.c

## Purpose
`macsec.c` implements mlx5e MACsec offload lifecycle, MACsec netdev offload callbacks, hardware object/key management, flow-steering rule management, ASO state handling, RX metadata mapping, and TX/RX datapath support.

## Important APIs/Data Structures
- `struct mlx5e_macsec` is the driver MACsec root with device list, RX SC xarray, mlx5 core device, ASO context, notifier, and workqueue.
- `struct mlx5e_macsec_device` represents one MACsec netdevice, with TX SAs and RX SC list.
- `struct mlx5e_macsec_sa` stores active state, association number, MACsec object id, encryption key id, next PN, SCI/SSCI/salt, flow-steering rule, and EPN state.
- `struct mlx5e_macsec_rx_sc` stores RX secure channel state, RX SAs, metadata destination, xarray element, and RCU linkage.
- `mlx5e_macsec_add/upd/del_txsa()`, `mlx5e_macsec_add/upd/del_rxsc()`, `mlx5e_macsec_add/upd/del_rxsa()`, and `mlx5e_macsec_add/upd/del_secy()` implement MACsec offload operations.
- `mlx5e_macsec_init()`/`mlx5e_macsec_cleanup()` create and destroy the root context, ASO state, notifier, and workqueue.

## Control Flow
Initialization verifies MACsec device support, allocates `struct mlx5e_macsec`, initializes ASO resources and xarray/list/mutex state, registers an object-change notifier, and stores the context on `priv`. Netdev build installs MACsec offload ops. Adding a SecY validates strict frame validation, default ICV length, protect-frames, and encryption support, then creates a per-MACsec-device context. TX/RX SA creation allocates driver SA objects, creates mlx5 encryption keys, creates MACsec general objects, and installs flow-steering rules when the SA and SecY/SC state are active.

RX SCs allocate a unique flow-steering id through the xarray and a `METADATA_MACSEC` destination used by RX SKBs. Deletion paths remove flow rules, destroy MACsec objects and keys, erase xarray entries, and use RCU-safe frees where datapath readers may still hold references. ASO support registers a DMA-backed UMR context, creates an ASO object, and handles async EPN threshold events through a workqueue that updates packet-number state.

TX datapath checks MACsec metadata on the SKB, finds the active TX SA, and causes WQE metadata to select the encrypt rule. RX datapath decodes CQE metadata, finds the RX SC by xarray id, attaches the MACsec metadata destination, and marks packets decrypted.

## Dependencies
The file depends on mlx5 firmware command layouts for MACsec general objects and ASO, `lib/crypto.h` encryption key helpers, `lib/aso.h`, `lib/macsec_fs.h` flow-steering helpers, Linux MACsec offload contexts, metadata destinations, xarray, RCU, workqueues, DMA mapping, and notifier APIs.

## Integration Points
`macsec.h` exposes lifecycle and datapath entry points to mlx5e netdev and TX/RX code. Flow rules are installed through `mlx5_macsec_fs_add_rule()` and removed through `mlx5_macsec_fs_del_rule()`. `macsec_stats.c` reads counters maintained by the MACsec flow-steering layer. The MACsec core calls this file through `struct macsec_ops` installed on the netdev.

## Risks
MACsec object attributes are security-sensitive: SCI/SSCI, salt byte order, replay window size, EPN overlap, encryption flag, and key id must match kernel MACsec state and firmware ABI. RX SC xarray ids are used on the datapath through CQE metadata, so delete ordering and RCU synchronization are critical. PN update is explicitly unsupported for TX/RX SA update paths. Feature validation rejects several MACsec modes; relaxing those checks would require corresponding flow and object support. Async ASO events allocate work and must not race teardown.

## Test/Build Signals
Build signals include `CONFIG_MLX5_MACSEC`, MACsec object firmware layouts, ASO helpers, and MACsec flow-steering APIs. Runtime signals include successful offload add/update/delete operations for SecY, TXSA, RXSC, and RXSA; correct rejection of unsupported validate/icv/protect/encrypt settings; encrypted TX and decrypted RX traffic; xarray lookup success for RX metadata; EPN event handling; clean teardown with no remaining SAs or rules; and ethtool MACsec counters moving.
