# Research: sources/linux/drivers/net/ethernet/netronome/nfp/crypto/ipsec.c

## Purpose
`ipsec.c` implements NFP IPsec/XFRM crypto offload. It translates kernel `xfrm_state` objects into firmware SA configuration messages, maintains an XArray mapping SA indexes to XFRM states, and annotates TX/RX packets with the metadata needed to use offloaded SAs.

## Important APIs/data structures
The firmware configuration ABI is represented by `struct nfp_ipsec_cfg_mssg` and `struct nfp_ipsec_cfg_add_sa`. The add-SA payload stores cipher/auth keys, AES-GCM salt, control-word bitfields for hash/cipher/mode/protocol/direction, SPI, PMTU, IPv4/IPv6 flags, and endpoint addresses.

`nfp_net_ipsec_cfg()` is the mailbox worker callback used with `nfp_net_sched_mbox_amsg_work()`. It writes the 64-word message into the mailbox, runs the IPsec mailbox command, reads the response, and maps firmware response codes to Linux errors.

The XFRM integration is `nfp_net_xfrm_add_state()` and `nfp_net_xfrm_del_state()` through `nfp_net_ipsec_xfrmdev_ops`. Public driver hooks are `nfp_net_ipsec_init()`, `nfp_net_ipsec_clean()`, `nfp_net_ipsec_tx_prep()`, and `nfp_net_ipsec_rx()`.

## Control flow
Initialization checks `NFP_NET_CFG_CTRL_IPSEC`, initializes `nn->xa_ipsec`, and attaches `xfrmdev_ops` to the netdev. Adding an XFRM state validates tunnel/transport mode, ESP/AH protocol, non-ESN replay, and crypto-offload type. It then maps authentication algorithms, truncation lengths, encryption/AEAD algorithms, key lengths, salt, address family, PMTU, encapsulation disable, and direction into the firmware SA struct.

After validation, `xa_alloc()` reserves a firmware SA index in the range `[0, NFP_NET_IPSEC_MAX_SA_CNT - 1]`. The add-SA mailbox command commits the SA; on success the kernel offload handle becomes `saidx + 1` because zero is invalid to the kernel. Deletion sends an invalidate-SA command and erases the XArray entry.

TX prep reads the XFRM input state and offload sequence from the SKB and fills `struct nfp_ipsec_offload`. RX handling validates the metadata SA index, installs a security path, looks up and holds the XFRM state, appends it to `sp->xvec`, and marks the SKB XFRM offload result as `CRYPTO_DONE`/`CRYPTO_SUCCESS`.

## Dependencies
The file depends on kernel XFRM APIs, `secpath_set()`, `xfrm_offload()`, `xfrm_state_hold()`, XArray allocation, PCI device IDs for device-specific algorithm restrictions, NFP mailbox scheduling, and NFP netdev control capabilities.

## Integration points
The netdev advertises XFRM operations only when IPsec firmware capability is present. The NFP datapath consumes `struct nfp_ipsec_offload` on TX and provides parsed metadata with `ipsec_saidx` on RX. Firmware SA programming is serialized through scheduled asynchronous mailbox work.

## Risks
Algorithm support is device- and firmware-specific: MD5/3DES are rejected on NFP3800, while CHACHA20-POLY1305 is accepted only on NFP3800 with strict ICV and key length. Bitfield layout in `struct nfp_ipsec_cfg_add_sa` is ABI-sensitive. RX assumes metadata indexes are one-based and bounded. Cleanup warns if XArray entries remain, so missing state deletion leaks offload state. Key copying uses full-word loops, so unsupported odd key sizes must be rejected before firmware programming.

## Test/build signals
Build coverage requires `CONFIG_NFP_NET_IPSEC`. Functional signals include successful XFRM state add/delete for supported ESP/AH, rejections with extack messages for unsupported modes/algorithms/ESN/offload types, correct `offload_handle` assignment, TX metadata population, RX secpath population, and clean `xa_empty()` at teardown.
