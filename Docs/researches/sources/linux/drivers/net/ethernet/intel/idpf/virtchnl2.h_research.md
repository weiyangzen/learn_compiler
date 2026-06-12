# Research: sources/linux/drivers/net/ethernet/intel/idpf/virtchnl2.h

## Purpose
`virtchnl2.h` defines the little-endian Virtchnl2 wire ABI used by the IDPF dataplane driver and the device control plane. It contains opcodes, capability bitmaps, queue/vport/vector/RSS/stat/event/MAC/PTP/LAN-memory/flow-steering message structures, and compile-time structure size checks.

## Important APIs/data structures
- `enum virtchnl2_op` assigns stable opcode values for version negotiation, capabilities, vport and queue lifecycle, RSS, vectors, events, stats, SR-IOV, PTP, LAN memory regions, and flow rules.
- Capability enums cover checksum/segmentation, RSS and flow types, header split, RSC, miscellaneous device features, action types, queue models, queue types, interrupt indexes, MAC address types, promiscuous flags, protocol header types, and PTP capability modes.
- Core message structs include `virtchnl2_version_info`, `virtchnl2_get_capabilities`, `virtchnl2_create_vport`, `virtchnl2_{config_tx_queues,config_rx_queues}`, `virtchnl2_add_queues`, `virtchnl2_alloc_vectors`, RSS LUT/key/hash, stats, events, MAC list, promisc info, PTP messages, memory regions, and flow-rule add/delete containers.
- `VIRTCHNL2_CHECK_STRUCT_LEN()` uses `static_assert()` to enforce exact fixed header sizes.

## Control flow
This header has no executable control flow, but it encodes the protocol flow used by the implementation. A driver first exchanges `VIRTCHNL2_OP_VERSION`, negotiates `VIRTCHNL2_OP_GET_CAPS`, creates a vport, receives queue register chunks, configures queues, enables queues, maps queues to vectors, and then uses feature-specific messages such as RSS, stats, MAC filters, PTP, loopback, SR-IOV, and flow rules. Several messages carry flexible arrays, so senders compute payload length from the fixed header plus counted entries.

## Dependencies
The header includes `<linux/if_ether.h>` for `ETH_ALEN` and uses kernel fixed-width endian types, `BIT()`/`BIT_ULL()` style constants from included kernel headers, flexible array annotations such as `__counted_by_le`, packed/aligned attributes for PTYPE data, and static assertions. `idpf_virtchnl.c`, `idpf_virtchnl_ptp.c`, `idpf_virtchnl.h`, and descriptor/XDP code depend on these definitions.

## Integration points
Every listed implementation file that sends or interprets Virtchnl2 messages depends on this ABI. `idpf_virtchnl.c` maps these message structures into adapter/vport/queue state, `idpf_virtchnl_ptp.c` uses the PTP section, and `virtchnl2_lan_desc.h` complements this file with descriptor formats referenced by vport descriptor ID negotiation. Flow steering and ethtool paths depend on protocol header/action structures and status codes.

## Risks
This is an ABI contract: enum values and fixed structure sizes must not change casually. All structures are little-endian, so implementation code must convert on every field boundary. Flexible array lengths are controlled by little-endian count fields and must be validated before use. Several comments document reserved opcode or bit ranges; reusing them without matching control-plane support would break interoperability. Packed PTYPE layout and nested flexible-array limitations require careful manual parsing.

## Test/build signals
The strongest build signals are the `VIRTCHNL2_CHECK_STRUCT_LEN()` static assertions and successful compilation of all users after any ABI change. Runtime protocol signals include successful version/capability negotiation, matching queue/vport reply sizes, correct parsing of variable-length PTYPE and flow-rule data, and control-plane acceptance of opcodes and capability bitmaps.
