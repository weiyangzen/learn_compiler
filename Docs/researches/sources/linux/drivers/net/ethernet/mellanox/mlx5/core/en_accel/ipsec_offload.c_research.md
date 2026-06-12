# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en_accel/ipsec_offload.c

## Purpose

This file manages mlx5 hardware IPsec objects, encryption keys, capability probing, ASO setup, and asynchronous IPsec object events. It is the hardware-object layer beneath the XFRM control plane and flow-steering rules.

## Important APIs/Data Structures

- `mlx5_ipsec_device_caps` derives driver-visible capability bits from mlx5 general, IPsec, Ethernet, flow-table, RoCE, and steering-mode capabilities.
- `mlx5_ipsec_create_sa_ctx` creates a DEK encryption key and a hardware IPsec general object for an SA.
- `mlx5_ipsec_free_sa_ctx` destroys the IPsec object and encryption key.
- `mlx5_accel_esp_modify_xfrm` modifies ESN fields on an existing IPsec object and updates cached SA attributes.
- `mlx5e_ipsec_aso_init`, `mlx5e_ipsec_aso_cleanup`, and `mlx5e_ipsec_aso_query` manage the global ASO context used for packet-offload lifetime and ESN state.

## Control Flow

Capability probing first rejects devices lacking IPsec offload, DEK support, IPsec object support, flow-table encrypt/decrypt support, or AES-GCM support, then accumulates feature bits for crypto, packet offload, priority, tunnel, ESP-in-UDP, RoCE, and ESN. SA context creation creates the encryption key, builds an IPsec object containing salt, IV, ICV length, key id, ESN fields, and optional packet-offload ASO state, then issues a general object create command. ASO initialization maps a DMA buffer, creates an ASO WQ, and registers an object-change notifier. Events queue work that queries ASO state, handles lifetime events, and triggers ESN updates.

## Dependencies

The file depends on mlx5 command interface, crypto key helpers, ASO library, DMA mapping, mlx5 notifier events, RoCE IPsec FS capability helpers, eswitch state, and the shared IPsec definitions in `ipsec.h`.

## Integration Points

`ipsec.c` calls the SA object APIs during XFRM state add/free and calls ASO init/cleanup during device IPsec init/cleanup. Flow steering uses the object id returned here as match metadata, and XFRM lifetime/ESN control relies on ASO event handling.

## Risks

Capability bits must match both hardware support and steering-mode limitations; advertising unsupported packet offload would lead to invalid flow programming. SA creation must unwind key creation if object creation fails. ASO query requires the XFRM state lock and a global ASO spinlock; missed locking can race object events or corrupt the shared DMA buffer.

## Test/Build Signals

Runtime signals include expected capability advertisement, successful create/destroy general-object commands, key create/destroy parity, ASO event delivery for ESN and lifetime thresholds, and timeout-free ASO CQ polling.
