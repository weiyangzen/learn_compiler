# Research: sources/linux/net/dsa/tag_qca.c

## Purpose
This file implements the Qualcomm Atheros QCA8K tagger. It adds a QCA in-frame header for normal TX/RX traffic and routes special management and MIB packets to switch-driver handlers.

## Important APIs/Data Structures
- QCA header constants and management header layout come from `linux/dsa/tag_qca.h`.
- `struct qca_tagger_data` is allocated on connect and stores optional handlers for register acknowledgements and MIB autocast packets.
- `qca_netdev_ops` registers `DSA_TAG_PROTO_QCA`, plus connect/disconnect callbacks and promiscuous conduit mode.

## Control Flow
- TX pushes the QCA header, inserts it after source MAC, sets version, from-CPU bit, and destination port mask.
- RX validates length and version, checks packet type, dispatches register acknowledgements or MIB packets to handler callbacks and consumes them, otherwise decodes source port and strips the tag.
- Connect allocates `ds->tagger_data`; disconnect frees it.

## Dependencies
- Uses bitfield, Ethernet, DSA, and QCA tag definitions plus local `tag.h`.
- Depends on DSA etype-header helpers and conduit user lookup.

## Integration Points
- Switch drivers can install `rw_reg_ack_handler` and `mib_autocast_handler` in tagger data.
- Promiscuous conduit mode allows switch-originated management/autocast frames to reach the tagger.
- Normal RX frames are demultiplexed to DSA user devices.

## Risks
- Management/MIB packets are consumed and never reach normal networking; missing handlers silently drop those packets.
- Version mismatch causes RX drops.
- The build-time `BUILD_BUG_ON` guards management header sizing but not all runtime tag semantics.

## Test/Build Signals
- Build signal is successful compilation with `linux/dsa/tag_qca.h` and QCA protocol alias generation.
- Runtime tests should cover normal source-port RX, version mismatch, register ACK dispatch, MIB dispatch, and handler absence.
