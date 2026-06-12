# Research: sources/linux/include/uapi/linux/ovpn.h

## Purpose
This header defines the generated Generic Netlink UAPI for the kernel OpenVPN data channel family named `ovpn`.

## Important APIs/Data Structures
The family name is `OVPN_FAMILY_NAME` with version `OVPN_FAMILY_VERSION`. Enums define cipher algorithms, peer deletion reasons, key slots, peer attributes, key configuration attributes, per-direction key attributes, top-level attributes, and commands. Notable attributes include peer ID, remote/local VPN and transport addresses, socket, keepalive settings, deletion reason, traffic counters, TX ID, key slot, key ID, cipher algorithm, encrypt/decrypt key directions, cipher key, and nonce tail.

## Control Flow
Userspace manages peers and keys through netlink commands such as `OVPN_CMD_PEER_NEW`, `OVPN_CMD_PEER_SET`, `OVPN_CMD_PEER_GET`, `OVPN_CMD_PEER_DEL`, `OVPN_CMD_KEY_NEW`, `OVPN_CMD_KEY_GET`, `OVPN_CMD_KEY_SWAP`, and `OVPN_CMD_KEY_DEL`. Notification commands report peer deletion, key swaps, and peer floating events. The `peers` multicast group distributes peer-related notifications.

## Dependencies
The file is generated from `Documentation/netlink/specs/ovpn.yaml` and has no explicit include statements. Consumers rely on Generic Netlink/YNL conventions for attribute typing and nesting.

## Integration Points
This ABI integrates with OpenVPN userspace control daemons and the kernel ovpn netlink family. It also integrates with socket passing, network namespace IDs, peer lifecycle notifications, and key rotation logic.

## Risks
Because the header is generated, manual edits would be overwritten and should be avoided. Attribute values start at 1, so zero is not a valid public attribute/command. Key slot and cipher algorithm enums must be synchronized with userspace crypto setup. `OVPN_NONCE_TAIL_SIZE` fixes nonce-tail size at 8 bytes.

## Test/Build Signals
Build checks should verify generated constants match YNL expectations. Runtime tests should create a peer, install primary and secondary keys, swap keys, query counters, receive multicast notifications, and validate rejection of malformed key direction or nonce-tail attributes.
