# Research: sources/linux/drivers/net/ethernet/intel/iavf/iavf_type.h

## Purpose
`iavf_type.h` defines foundational IAVF hardware, descriptor, status, capability, and statistics types. It is the low-level contract for register masks, AdminQ callbacks, queue/VSI identifiers, hardware metadata, Rx/Tx descriptor layouts, descriptor bit fields, and Ethernet statistics.

## Important APIs/Data Structures
Important macros include `IAVF_MASK()`, `IAVF_MAX_VSI_QP`, `IAVF_MAX_VF_VSI`, `IAVF_MAX_CHAINED_RX_BUFFERS`, and `IAVF_DESC_UNUSED()`. Enums define debug masks, VSI types, queue types, PCI bus type/speed/width, Rx filter status values, Rx error/status fields, Rx programming status values, Tx descriptor data types, Tx descriptor command bits, Tx context descriptor command bits, and tunnel/offload encodings.

Key structures are `struct iavf_hw_capabilities`, `struct iavf_mac_info`, `struct iavf_bus_info`, `struct iavf_hw`, `struct iavf_rx_desc`, `struct iavf_tx_desc`, `struct iavf_tx_context_desc`, and `struct iavf_eth_stats`. `struct iavf_rx_desc` is a 32-byte descriptor with legacy and flex interpretation masks for length, packet type, checksum/error flags, RSS, VLAN tags, and timestamp high bits. `struct iavf_tx_desc` and `struct iavf_tx_context_desc` define transmit data and context descriptor programming fields.

## Control Flow
There is no executable control flow beyond compile-time declarations and a `static_assert` validating the Rx descriptor size. Runtime code uses these definitions to decode Rx writebacks, build Tx descriptors, compute available ring descriptors, and track per-VSI statistics.

## Dependencies
The header includes `iavf_status.h`, `iavf_osdep.h`, `iavf_register.h`, `iavf_adminq.h`, and `iavf_devids.h`. It uses kernel fixed-width and endian types, Ethernet constants, bit macros such as `GENMASK_ULL()` and `BIT()`, and AdminQ descriptor types.

## Integration Points
`iavf_txrx.c` consumes the descriptor masks and command bits extensively for Rx decode and Tx descriptor construction. `iavf_register.h` depends on `IAVF_MASK()` as included through this header. `iavf_virtchnl.c` stores PF-provided configuration into `struct iavf_hw`, updates `struct iavf_eth_stats`, and uses queue/VSI constants. AdminQ code uses `struct iavf_hw` and `IAVF_ADMINQ_CALLBACK`.

## Risks
Descriptor layouts and bit masks must match hardware and virtchnl descriptor format contracts exactly; mistakes can corrupt packet lengths, offloads, VLAN tags, timestamps, or DMA command fields. `IAVF_DESC_UNUSED()` relies on correct ring index maintenance and reserves one descriptor. `struct iavf_hw` is shared driver state, so changes can affect AdminQ, PCI identity, and debug paths.

## Test/Build Signals
Build-time `static_assert(sizeof(struct iavf_rx_desc) == 32)` is an important descriptor layout signal. Runtime signals include correct Rx parsing for legacy/flex descriptors, Tx checksum/TSO/tunnel/VLAN offloads, stable AdminQ operation, and accurate netdev statistics after `VIRTCHNL_OP_GET_STATS`.
