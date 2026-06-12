# Research: sources/linux/drivers/net/ethernet/chelsio/inline_crypto/ch_ipsec/chcr_ipsec.c

## Purpose

`chcr_ipsec.c` implements Chelsio T6 inline IPsec transmit crypto offload. It registers as a cxgb4 upper-layer driver, exposes XFRM device-offload callbacks, validates and stores IPsec Security Association state, builds hardware crypto work requests for ESP/AES-GCM packets, and transmits offloaded packets through Chelsio Ethernet TX queues.

## Important APIs and Data Structures

- `ch_ipsec_uld_info` registers the module with cxgb4 as `CXGB4_ULD_IPSEC`, providing add, state-change, TX handler, and XFRM device ops callbacks.
- `ch_ipsec_xfrmdev_ops` provides `xdo_dev_state_add`, `xdo_dev_state_delete`, `xdo_dev_state_free`, and `xdo_dev_state_advance_esn`.
- `ch_ipsec_xfrm_add_state()` validates offload eligibility, allocates `struct ipsec_sa_entry`, sets authentication size, ESN state, key material, salt, GHASH key, and stores it in `x->xso.offload_handle`.
- `ch_ipsec_setauthsize()` maps XFRM AEAD ICV sizes to Chelsio HMAC control values.
- `ch_ipsec_setkey()` accepts AES-GCM key material, separates the 4-byte salt, prepares the AES key, computes GHASH H, and fills the Chelsio key-context fields.
- `ch_ipsec_xmit()` is the ULD TX handler that prepares descriptors, maps packet data when needed, builds the crypto WR, writes immediate data or SGLs, advances the queue, and rings the TX doorbell.
- Helper builders include `calc_tx_sec_flits()`, `ch_ipsec_crypto_wreq()`, `copy_key_cpltx_pktxt()`, `copy_cpltx_pktxt()`, and `copy_esn_pktxt()`.

## Control Flow

Module initialization calls `cxgb4_register_uld()` with the IPsec ULD descriptor. When a cxgb4 device appears, `ch_ipsec_uld_add()` allocates a per-device context and `ch_ipsec_uld_state_change()` adds or removes it from the module list on UP/DOWN/DETACH transitions.

XFRM state add is a strict validation pipeline: reject separate authentication/compression algorithms, non-IPv4/IPv6 families, unsupported modes, non-ESP protocols, encapsulation, missing AEAD, unsupported ICV/key lengths, TFC padding, missing or non-`seqiv` geniv, and non-crypto offload types. On success, the driver takes a module reference, allocates SA storage, configures auth/key context, records ESN, and attaches the SA to the XFRM offload handle. Free releases the SA and module reference.

Transmit flow starts in `ch_ipsec_xmit()`. It recovers the XFRM state from the SKB, verifies exactly one security path entry, selects the Chelsio TX queue, reclaims completed descriptors, computes flits/descriptors, stops the queue if credits are insufficient, DMA-maps non-immediate SKBs, emits a `FW_ULPTX_WR` carrying `CPL_TX_SEC_PDU`, key context, TX packet CPL, optional ESN AAD/IV material, and packet data/SGL, advances the software producer index, and rings the hardware doorbell.

## Dependencies

The file depends on Linux module, netdevice, SKB, XFRM, ESP, VLAN, and crypto APIs. It includes `chcr_ipsec.h`, which pulls in Chelsio cxgb4 ULD, hardware message, and crypto helper headers. It calls cxgb4 helper functions such as `cxgb4_register_uld()`, `cxgb4_unregister_uld()`, `cxgb4_reclaim_completed_tx()`, `cxgb4_map_skb()`, `cxgb4_inline_tx_skb()`, `cxgb4_write_sgl()`, and `cxgb4_ring_tx_db()`. It also uses AES helper routines and Chelsio CPL/ULPTX macros to build hardware work requests.

## Integration Points

- Hooks into the network stack through XFRM device offload callbacks on Chelsio netdevices.
- Hooks into cxgb4 as an upper-layer driver and receives device state and TX handler calls from the base driver.
- Shares Chelsio TX queues (`struct sge_eth_txq`, `struct sge_txq`) and descriptor mechanics with the Ethernet driver.
- Uses XFRM offload state (`x->xso.offload_handle`) as the lifetime link between kernel SA state and Chelsio hardware key context.
- Updates adapter IPsec statistics through `adap->ch_ipsec_stats.ipsec_cnt`.

## Risks

- `ch_ipsec_xfrm_add_state()` calls `ch_ipsec_setkey()` but does not propagate its return value, so invalid key handling depends on prior length checks and may still leave partially initialized SA fields if AES preparation fails.
- Queue wrap handling in the WR/key/SGL copy helpers is delicate and must stay aligned with Chelsio descriptor sizes.
- The transmit path assumes `skb_sec_path(skb)` is present and has a valid length; malformed or unexpected SKBs can be dropped.
- Module/device context list updates use a mutex for UP but remove entries without taking the same mutex in state-change DOWN/DETACH, which is a concurrency area to inspect against cxgb4 callback serialization.
- Only AES-GCM with specific key and ICV sizes is supported; future XFRM algorithm expansion must update validation and key-context construction together.
- ESN handling injects synthetic AAD/IV material and changes offsets; off-by-one or offset drift can break authentication.

## Test and Build Signals

Build signals include successful `ch_ipsec` module compilation with cxgb4 and Chelsio crypto headers, plus modpost resolution of cxgb4 ULD symbols. Runtime signals include module registration, device UP/DOWN callbacks, successful `ip xfrm` SA offload for supported AES-GCM ESP states, rejection messages for unsupported states, packet TX through `ch_ipsec_xmit()`, descriptor reclaim without leaks, correct VLAN/checksum behavior, and successful ESP traffic with and without ESN. Negative tests should cover unsupported modes, bad ICV/key lengths, queue-full TX, DMA mapping failure, and module unload while offloaded SAs exist.
