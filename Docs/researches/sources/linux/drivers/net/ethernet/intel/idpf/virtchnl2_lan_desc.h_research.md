# Research: sources/linux/drivers/net/ethernet/intel/idpf/virtchnl2_lan_desc.h

## Purpose
`virtchnl2_lan_desc.h` defines Virtchnl2 LAN transmit and receive descriptor IDs, descriptor capability bitmasks, RX status/error masks, and RX descriptor writeback layouts for IDPF single-queue and split-queue datapaths.

## Important APIs/data structures
- `enum virtchnl2_tx_desc_ids` and `enum virtchnl2_rx_desc_ids` define stable descriptor IDs and masks used during vport descriptor capability negotiation.
- RX mask macros define ptype, length, generation, buffer queue, timestamp, checksum, status, and error fields for base, flex, and advanced flex descriptors.
- `struct virtchnl2_splitq_rx_buf_desc` and `struct virtchnl2_singleq_rx_buf_desc` define buffer descriptor formats posted by software.
- `struct virtchnl2_singleq_base_rx_desc`, `struct virtchnl2_rx_flex_desc_nic`, and `struct virtchnl2_rx_flex_desc_adv_nic_3` define hardware writeback formats.
- `union virtchnl2_rx_desc` provides common storage/access for supported RX writeback formats.

## Control flow
This header has no runtime control flow. The driver negotiates supported descriptor IDs through vport creation, then datapath code selects the appropriate descriptor format for single-queue base/flex or split-queue advanced flex operation. XDP code overlays `struct idpf_xdp_rx_desc` on `virtchnl2_rx_flex_desc_adv_nic_3` fields and extracts ptype, hash, buffer ID, EOP, generation, length, and timestamp bits.

## Dependencies
The header includes `<linux/bits.h>` and uses little-endian kernel types. It is part of the Virtchnl2 ABI used by `virtchnl2.h` consumers and by datapath headers such as `xdp.h` and queue/descriptor code. The bit definitions assume hardware descriptor layout and fixed qword ordering.

## Integration points
`idpf_check_supported_desc_ids()` uses descriptor ID masks to decide whether CP-provided vport descriptor support is sufficient or whether the driver must fall back to defaults/base descriptors. `xdp.h` statically asserts that its compact XDP RX descriptor view matches `virtchnl2_rx_flex_desc_adv_nic_3`. Queue configuration code advertises RX descriptor IDs in `virtchnl2_rxq_info`.

## Risks
Descriptor IDs and bit positions are hardware ABI and must remain stable. Misaligned field masks or endian assumptions can corrupt packet length, ptype, checksum, timestamp, or buffer-id interpretation. SplitQ and SingleQ share descriptor ID value 2 but mean different layouts depending on queue model, so users must gate interpretation by model. The advanced flex descriptor has overlapping union fields, making incorrect consumers easy to write.

## Test/build signals
Compile signals include successful builds of descriptor consumers and the `static_assert()` in `xdp.h` that checks XDP descriptor size compatibility. Runtime signals include correct RX packet lengths, ptype lookup indexes, RSS hash metadata, timestamp metadata, buffer recycling in split queue mode, and successful vport creation when CP advertises descriptor support.
