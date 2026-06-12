# Research: sources/linux/drivers/net/ethernet/ibm/ibmveth.h

## Purpose

`ibmveth.h` defines the hypervisor-call wrappers, constants, descriptor formats, buffer-pool structures, RX queue layout, and adapter state for the IBM Power Virtual Ethernet driver.

## Important APIs/Data Structures

- Hcall wrappers/macros include `h_register_logical_lan`, `h_free_logical_lan`, `h_add_logical_lan_buffer(s)`, `h_send_logical_lan`, `h_illan_attributes`, `h_multicast_ctrl`, and `h_change_logical_lan_mac`.
- `IBMVETH_ILLAN_*` constants describe firmware attributes for checksum, large send, active trunk, multi-buffer RX, and padded checksum behavior.
- Pool constants define five RX pools, default entitlement, buffer overhead, MTU bounds, max pool sizes, list sizes, max TX buffer size, and queue limits.
- `struct ibmveth_buff_pool` tracks RX pool sizing, active state, available count, producer/consumer indexes, free map, DMA addresses, SKBs, and sysfs kobject.
- `struct ibmveth_rx_q` describes the hypervisor-populated receive queue.
- `struct ibmveth_adapter` is the private driver state used by `ibmveth.c`.
- `union ibmveth_buf_desc` and `struct ibmveth_rx_q_entry` define endian-sensitive TX/RX descriptors shared with the hypervisor.

## Control Flow

This header has no standalone execution. `ibmveth.c` uses its wrappers to perform all hypervisor operations, uses pool defaults during probe, allocates and replenishes `ibmveth_buff_pool` instances during open/NAPI, and interprets RX queue descriptor flags through the defined masks.

## Dependencies

It assumes POWER hypervisor call APIs, VIO unit addresses, DMA address types, SKB pointers, atomics, kobjects, and netdev structures are available from including C files. Descriptor field order depends on host endianness.

## Integration Points

The constants and structures are the ABI boundary among the Linux driver, the POWER hypervisor, and VIOS logical LAN. Sysfs pool attributes operate directly on `struct ibmveth_buff_pool`, and ethtool statistics read fields from `struct ibmveth_adapter`.

## Risks

Descriptor endian layout is critical because descriptors are passed as `u64` values to firmware. Correlators encode pool/index in 64 bits; stale or invalid values can corrupt pool state if not checked. Static pool default arrays live in the header, so inclusion discipline matters. Buffer size and MTU constants must remain compatible with hypervisor expectations and TX long-term buffer limits.

## Test/Build Signals

Compilation with `ibmveth.c` validates structure and hcall wrapper usage. Runtime validation includes successful logical LAN registration, RX buffer add hcalls, descriptor flag interpretation, checksum/large-send feature negotiation, sysfs pool reporting, and ethtool statistics based on adapter fields.
