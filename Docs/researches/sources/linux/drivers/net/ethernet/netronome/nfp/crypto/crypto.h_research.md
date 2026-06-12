# Research: sources/linux/drivers/net/ethernet/netronome/nfp/crypto/crypto.h

## Purpose
`crypto.h` is the shared local interface for NFP network crypto offload support. It exposes kTLS and IPsec driver hooks to the rest of the NFP netdev code while compiling to harmless stubs when the relevant kernel configuration options are disabled.

## Important APIs/data structures
`struct nfp_net_tls_offload_ctx` is the driver-private TLS context stored in the kernel TLS driver state area. It carries the two-word firmware handle for both directions and a TX-only `next_seq` after the `rx_end` marker, allowing compile-time layout checks in `tls.c`.

The TLS API is `nfp_net_tls_init()` and `nfp_net_tls_rx_resync_req()` when `CONFIG_TLS_DEVICE` is enabled. Without that config, initialization succeeds as a no-op and RX resync requests return `-EOPNOTSUPP`.

`struct nfp_ipsec_offload` is the compact metadata emitted on TX for IPsec offload: high/low sequence number and firmware/kernel offload handle. The IPsec API is `nfp_net_ipsec_init()`, `nfp_net_ipsec_clean()`, `nfp_net_ipsec_tx_prep()`, and `nfp_net_ipsec_rx()` when `CONFIG_NFP_NET_IPSEC` is enabled; otherwise init/clean are inline no-ops and the packet helpers are absent from the interface.

## Control flow
This header has no executable control flow beyond compile-time selection. It defines which call sites can be compiled depending on `CONFIG_TLS_DEVICE` and `CONFIG_NFP_NET_IPSEC`, and it ensures callers can always invoke TLS init and IPsec init/clean even on builds without those features.

## Dependencies
The header forward-declares `struct net_device`, `struct nfp_net`, `struct nfp_net_tls_resync_req`, `struct nfp_net_dp`, `struct sk_buff`, and `struct nfp_meta_parsed` through included or surrounding driver headers. It depends on kernel TLS state size contracts indirectly through `struct nfp_net_tls_offload_ctx`, which is checked in `tls.c`.

## Integration points
NFP netdev initialization calls the init helpers to attach TLS or XFRM operations when firmware and kernel configuration support them. RX data paths can call `nfp_net_tls_rx_resync_req()` for firmware kTLS resync events and `nfp_net_ipsec_rx()` for IPsec metadata. TX data paths can use `nfp_net_ipsec_tx_prep()` to fill NFP descriptor metadata.

## Risks
The TLS context layout is tight: RX has less driver state space than TX, so fields after `rx_end` must stay TX-only. Conditional stubs can hide missing feature support unless call sites handle `-EOPNOTSUPP` correctly. IPsec packet helpers are only declared under `CONFIG_NFP_NET_IPSEC`, so call sites must be guarded consistently.

## Test/build signals
Important build signals are all four combinations of `CONFIG_TLS_DEVICE` and `CONFIG_NFP_NET_IPSEC`. Runtime validation comes from TLS feature registration, TLS RX resync handling, IPsec XFRM registration, and packet metadata paths in the corresponding `.c` files.
