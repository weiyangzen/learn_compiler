# Research: sources/linux/drivers/net/ovpn/io.c

## Purpose
This file implements the OpenVPN data path between the virtual ovpn netdevice and transport sockets. It selects peers, segments and encrypts outbound IP packets, sends encrypted packets over UDP or TCP, decrypts inbound transport packets, validates packet IDs and source ownership, and injects plaintext into the ovpn interface.

## Important APIs/Data Structures
Public APIs are `ovpn_net_xmit`, `ovpn_recv`, `ovpn_xmit_special`, `ovpn_encrypt_post`, and `ovpn_decrypt_post`. `ovpn_keepalive_message` defines the 16-byte keepalive payload. The code uses `struct ovpn_peer`, `struct ovpn_crypto_key_slot`, `struct ovpn_socket`, skb control block fields from `skb.h`, peer stats, and device dstats.

## Control Flow
TX from the netdevice resets conntrack, validates IPv4/IPv6 protocol, finds a peer by destination VPN address, drops dst, optionally GSO-segments, share-checks each skb, accounts VPN TX bytes, and encrypts each packet with the peer primary key. Encryption completion frees temporary crypto storage, handles nonce exhaustion by killing the key and notifying userspace, sends the ciphertext through UDP or TCP socket helpers, updates link stats and last-sent time, then drops references.

RX records link RX stats, selects a key slot by key id from the packet, and starts AEAD decrypt. Decrypt completion validates packet ID replay state, updates endpoint information for UDP peers, strips OpenVPN overhead, identifies plaintext IP protocol, handles keepalive/null packets, performs reverse-path peer source checks, and submits valid plaintext to GRO cells while updating VPN/device RX stats. Special transmit allocates a small skb for keepalive or out-of-band data and reuses the normal encryption path.

## Dependencies
The file depends on AEAD crypto callbacks, peer lookup and reference management, bind endpoint matching/update, OpenVPN protocol helpers, UDP/TCP transport send helpers, socket RCU pointers, GRO cells, GSO segmentation, skbuff helpers, netfilter conntrack reset, and device statistics.

## Integration Points
`main.c` installs `ovpn_net_xmit` as the netdev TX callback. UDP/TCP receive code calls `ovpn_recv` after identifying a peer. Key management in `crypto.c` provides key slots. Netlink notifications report key swap requirements after nonce exhaustion.

## Risks
The crypto path may complete synchronously or asynchronously, so peer and key references must be held until completion. Error paths must free skb lists and update drop counters without double-freeing skbs passed to sockets or GRO. RPF failures prevent a peer from injecting traffic for another peer's VPN address. Keepalive packets are consumed without counting as drops. GSO segmentation can produce skb lists that require careful list handling.

## Test/Build Signals
Tests should transmit IPv4 and IPv6 packets through P2P and MP peer lookup, segment GSO packets, handle missing peers or keys, receive valid encrypted packets, reject replayed packet IDs, process keepalives, update UDP endpoints, fail RPF checks, send over TCP and UDP sockets, and trigger nonce exhaustion notification.
