# Research: sources/linux/net/dsa/tag_dsa.c

## Purpose
This file implements Marvell regular DSA and Ethertype DSA tagging. It translates between Ethernet/VLAN layouts and DSA headers, handles trapped versus forwarded CPU-bound frames, and registers both `dsa` and `edsa` tag protocols.

## Important APIs/Data Structures
- `enum dsa_cmd` models tag commands: `TO_CPU`, `FROM_CPU`, `TO_SNIFFER`, and `FORWARD`.
- `enum dsa_code` models TO_CPU reason codes used to distinguish traps from mirrored/forwarded traffic.
- `dsa_xmit_ll()` and `dsa_rcv_ll()` implement the common 4-byte DSA header logic; EDSA adds an extra 4-byte Ethertype prefix.
- `dsa_netdev_ops` and `edsa_netdev_ops` register `DSA_TAG_PROTO_DSA` and `DSA_TAG_PROTO_EDSA`.

## Control Flow
- TX chooses `FORWARD` for offloaded bridge forwarding and `FROM_CPU` otherwise, sets device/port tuple, and either converts an existing 802.1Q tag into a DSA tag or creates a fresh DSA tag with standalone or bridged VID.
- RX parses the command, rejects unsupported commands or remote management frames, identifies traps versus mirrored/forwarded packets, decodes source device/port, and handles trunk/LAG packets specially.
- RX either converts tagged DSA headers back into 802.1Q headers with checksum adjustment or strips untagged DSA and optional EDSA prefix bytes.
- EDSA TX/RX wrap the low-level helpers by adding or removing the Ethertype DSA prefix.

## Dependencies
- Uses Marvell constants from `linux/dsa/mv88e6xxx.h`, Ethernet/VLAN helpers, and local `tag.h`.
- Depends on DSA bridge metadata, LAG lookup, user lookup, and offload forwarding marking.

## Integration Points
- Registered through `module_dsa_tag_drivers()` for DSA core tag selection.
- Bridges and LAGs influence TX command/device encoding and RX skb destination.
- The receive path integrates with upper bridge behavior by setting `dsa_default_offload_fwd_mark()` for non-trap traffic.

## Risks
- Correct VLAN-to-DSA conversion depends on packet layout and checksum state; mistakes corrupt VLAN metadata.
- LAG/trunk packets are injected into a LAG netdev instead of a DSA user netdev, requiring special offload mark handling.
- Reserved TO_CPU codes and unsupported commands are dropped, which is conservative but may reject future hardware behavior.
- EDSA prefix stripping depends on precise `extra` accounting.

## Test/Build Signals
- Build signal requires enabling DSA and EDSA tag protocols and verifying both aliases.
- Runtime tests should cover untagged, VLAN-tagged, bridge-offloaded, trap, mirror, and LAG/trunk RX/TX paths.
- Checksum-complete packets should be tested across DSA-to-802.1Q header conversion.
