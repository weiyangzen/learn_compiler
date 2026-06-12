# Research: sources/linux/drivers/net/ethernet/intel/idpf/idpf_lan_txrx.h

## Purpose
`idpf_lan_txrx.h` defines hardware-facing Tx/Rx descriptor constants, RSS hash identifiers, default RSS capability masks, Tx completion formats, base and flexible Tx descriptor layouts, and context descriptor bitfields used by the IDPF datapath.

## Important APIs/Data Structures
`enum idpf_rss_hash` enumerates hardware RSS packet-type hash selectors, while `IDPF_DEFAULT_RSS_HASH` and `IDPF_DEFAULT_RSS_HASH_EXPANDED` define default RSS enablement masks. Tx descriptor data structures include `struct idpf_base_tx_desc`, `struct idpf_splitq_4b_tx_compl_desc`, `struct idpf_splitq_tx_compl_desc`, `struct idpf_base_tx_ctx_desc`, `struct idpf_flex_tx_desc`, `struct idpf_flex_tx_sched_desc`, `struct idpf_flex_tx_tso_ctx_qw`, and `union idpf_flex_tx_ctx_desc`.

The descriptor command/type enums and masks describe base data descriptors, base context descriptors, flex data descriptors, flex scheduler descriptors, flex TSO context descriptors, and Tx completion descriptor fields.

## Control Flow
There is no runtime control flow in this header. Datapath code composes descriptor qwords using these masks, writes DMA addresses and command/type fields into descriptor rings, and decodes completion descriptors by applying these masks to writeback data.

## Dependencies
This header includes `<linux/bits.h>` and relies on endian-annotated kernel integer types such as `__le16`, `__le32`, and `__le64`. It is consumed by single-queue and split-queue Tx/Rx implementation files, queue setup code, and PTP timestamp descriptor paths.

## Integration Points
`idpf_singleq_txrx.c` uses base descriptor commands, context descriptor fields, tunneling fields, and descriptor done values while transmitting and cleaning packets. PTP Tx timestamping uses flex context timestamp masks. RSS setup in virtchnl and ethtool code uses the default RSS hash masks. Split queue code uses the completion descriptor formats to reclaim Tx buffers.

## Risks
Descriptor layout definitions must match firmware and hardware exactly; bitfield drift can produce silent packet corruption or hangs. The macro `IDPF_TX_CTX_MSS_M` is defined as `GENMASK_ULL(50, 63)`, an unusual reversed range compared with the rest of the file, and should be treated as a build/semantic risk unless the local `GENMASK_ULL` handles it as intended. Base and flex descriptor command fields have different bit offsets, so reusing the wrong mask in datapath code would produce invalid descriptors.

## Test/Build Signals
Build signals include successful compilation of descriptor users and no mask-range warnings. Runtime signals include correct Tx checksum/TSO behavior, successful Tx completion cleanup, working RSS hashing, and no device errors for malformed descriptors. Packet tests should include IPv4, IPv6, tunneled traffic, TSO, SCTP/UDP/TCP checksum offload, and RSS distribution.
