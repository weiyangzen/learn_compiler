# Research: sources/linux/include/linux/dsa/tag_qca.h

## Purpose
This header defines Qualcomm/Atheros DSA tag layouts and in-band management packet structures.

## Important APIs/data structures
- QCA header constants define header length, version, receive and transmit bitfields, packet types, CPU/from-CPU controls, and destination port bits.
- Management constants define Ethernet-embedded MDIO sequence, command, data, padding, packet length, and command bitfields.
- `struct qca_mgmt_ethhdr` and `struct mib_ethhdr` model packed management/MIB pseudo-Ethernet headers.
- `enum mdio_cmd` distinguishes MDIO write and read.
- `struct qca_tagger_data` supplies callbacks for register read/write acknowledgements and MIB autocast packets.

## Control flow
Transmit paths populate the QCA header fields to indicate CPU-origin traffic, packet type, priority, and destination. Receive paths parse version, type, tagged flag, and source port. In-band management flows send MDIO packets using `qca_mgmt_ethhdr` and dispatch acknowledgements or MIB autocast frames to callbacks.

## Dependencies
The header depends on Linux integer/endian types and bitfield macros. It forward-declares DSA switch and skb types.

## Integration points
It connects QCA DSA tagger code with switch management callbacks and hardware-specific MDIO-over-Ethernet control frames.

## Risks
The packed management structures and bit positions are wire-format ABI. Sequence, check-code, length, and address fields must be encoded exactly or the switch ignores or misroutes management packets. Callback pointers must be valid before management/autocast frames are delivered.

## Test/build signals
Build coverage comes from QCA tagger and switch code. Runtime signals include correct source-port decoding, successful in-band register read/write acknowledgements, and MIB autocast callback delivery.
