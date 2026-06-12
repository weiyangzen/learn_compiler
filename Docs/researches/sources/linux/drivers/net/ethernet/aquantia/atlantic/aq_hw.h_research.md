# Research: sources/linux/drivers/net/ethernet/aquantia/atlantic/aq_hw.h

## Purpose
Defines the abstract hardware interface and shared hardware state for Atlantic NIC generations. It separates common NIC code from chip-specific implementations through capability structures, state flags, and operation tables.

## Important APIs/Data Structures
`struct aq_hw_caps_s` describes hardware features, rings, IRQs, descriptor limits, MTU, media type, private data size, and quirks. `struct aq_hw_link_status_s` and `struct aq_stats_s` carry link and counter state. `struct aq_hw_s` stores MMIO base, flags, config pointer, firmware ops, mailbox/RPC state, stats, speed, interrupt moderation, chip features, PTP offset, PHY ID, and private hardware data. `struct aq_hw_ops` is the large chip-specific vtable for ring operations, reset/init/start/stop, IRQs, filters, multicast, RSS, rate limit, stats, offload, PTP, loopback, temperature, and module EEPROM. `struct aq_fw_ops` abstracts firmware functions.

## Control Flow
The header has no executable code, but controls dispatch: higher layers call `aq_nic->aq_hw_ops` or `aq_fw_ops`, and generation-specific files implement the callbacks. Flags encode started/stopping/resetting/error/link state.

## Dependencies
Includes common IDs/rates, RSS data, and hardware utility mailbox definitions. It assumes Linux networking, firmware, and MMIO infrastructure through included headers and forward declarations.

## Integration Points
Used by `aq_main.c`, `aq_ethtool.c`, `aq_filters.c`, `aq_hw_utils.c`, MACsec, PTP, NIC core, PCI probe, and hardware generation implementations.

## Risks
Vtable contract drift can break feature paths across hardware generations. Capability limits must match silicon or userspace can request invalid rings/queues/filters. Error flags drive unplug/hardware-failure propagation, so missed flag updates can hide fatal device loss.

## Test/Build Signals
Build all Atlantic hardware generations and optional PTP/MACsec. Runtime validation includes ring operation, filter programming, RSS, loopback, stats, temperature, EEPROM, and link-state behavior across supported device IDs.
