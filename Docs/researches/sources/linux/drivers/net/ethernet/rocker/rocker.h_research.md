# Research: sources/linux/drivers/net/ethernet/rocker/rocker.h

## Purpose
This header defines the shared software-facing Rocker driver state and the "world" operations interface used by the Rocker core and OF-DPA implementation. It is the internal contract between Rocker PCI/netdev/ring code and the switchdev/offload personality code.

## Important APIs/Data Structures
`struct rocker_desc_info` tracks one DMA descriptor's mapped data buffer, buffer size, TLV payload size, descriptor pointer, and DMA address. `struct rocker_dma_ring_info` describes a command, event, TX, or RX ring with size, head/tail, descriptor memory, descriptor-info array, DMA address, and hardware type.

`struct rocker_port` represents one physical front-panel port netdev. It stores the netdev, parent `struct rocker`, world-private pointer, port identifiers, TX/RX NAPI objects, and TX/RX DMA rings. `struct rocker` represents the PCI switch instance with PCI device, BAR address, MSI-X entries, port array, hardware switch id, command/event rings, FIB notifier, selected world operations, workqueue, and world-private pointer.

The main declared APIs are `rocker_port_dev_lower_find()`, `rocker_cmd_exec()`, and `rocker_port_set_learning()`. `struct rocker_world_ops` is a large callback table for world initialization, per-port lifecycle, bridge attributes, VLAN/FDB objects, master link changes, neighbor updates, learned MAC events, and IPv4 FIB add/delete/abort handling. `rocker_ofdpa_ops` is the provided world implementation.

## Control Flow
The header has no executable control flow. At runtime, the Rocker core allocates `struct rocker`, creates `struct rocker_port` instances, executes commands through `rocker_cmd_exec()`, and delegates switchdev, bridge, neighbor, FIB, port, and event behavior through the selected `rocker_world_ops` callbacks.

## Dependencies
The header depends on kernel, types, netdevice, notifier, neighbour, and switchdev headers. It includes `rocker_hw.h` for hardware descriptor, TLV, mode, register, and constant definitions.

## Integration Points
This header links `rocker_main.o`, `rocker_tlv.o`, and `rocker_ofdpa.o` together. The core driver uses the generic structures and calls into `rocker_ofdpa_ops`; the OF-DPA code uses command execution and port structures to program hardware flows/groups and react to switchdev events.

## Risks
The world-ops table is broad, so adding a new offload behavior requires consistent callback implementation and cleanup across global and per-port lifecycles. Command execution callbacks depend on descriptor/TLV memory prepared by the caller; incorrect `tlv_size` or mapped buffer state can corrupt command processing. NAPI and DMA ring state live in per-port structures, so lifecycle ordering must keep rings valid until callbacks and NAPI are stopped.

## Test/Build Signals
Build signals are successful compilation of all Rocker component objects against the shared structures and callback prototypes. Runtime signals include command ring execution succeeding, per-port NAPI/ring setup, switchdev bridge/VLAN/FDB operations reaching world callbacks, FIB notifier callbacks being accepted or aborted, and OF-DPA mode initialization through `rocker_ofdpa_ops`.
