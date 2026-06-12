# Research: sources/linux/drivers/net/ethernet/ti/icssg/icssg_classifier.c

## Purpose

`icssg_classifier.c` programs ICSSG MII-G RT classifier registers for MAC address filtering, multicast filtering, promiscuous mode, source-address validation support, and HSR/PRP PTP frame classification. It is a register-programming helper module for the ICSSG Ethernet driver.

## Important APIs/Data Structures

- Exported functions: `icssg_class_set_host_mac_addr()`, `icssg_class_set_mac_addr()`, `icssg_class_disable()`, `icssg_class_default()`, `icssg_class_promiscuous_sr1()`, `icssg_class_add_mcast_sr1()`, `icssg_ft1_set_mac_addr()`, and `icssg_ft3_hsr_configurations()`.
- `struct miig_rt_offsets` defines per-slice offsets for MAC registers, FT1/FT3 tables, classifier enable/config/gate registers, rate/stat registers, and HSR/VLAN fields.
- FT1 helpers configure destination-address slots, masks, start/length, and comparison type.
- FT3 programming supports PTP EtherType matching inside HSR/PRP frames.
- RX class helper functions set AND/OR filter words, classifier selector type, gate state, and read current OR filters.

## Control Flow

- `icssg_class_disable()` enables RX_L2_G, clears all classifier AND/OR filters, sets selectors to OR mode, sets gate allow/phase bits, disables all FT1 slots, clears DA/masks, and clears classifier config 2.
- `icssg_class_default()` starts from disabled state, then configures one or five classifiers depending on silicon revision to accept broadcast and the programmed PRU MAC address, optionally multicast, and selects OR_OR_AND behavior.
- `icssg_class_promiscuous_sr1()` starts from disabled state and sets RAW_MASK on the in-use classifiers to bypass filtering.
- `icssg_class_add_mcast_sr1()` reserves two FT1 slots for known reserved/IPv4 multicast prefixes, then adds netdev multicast addresses until FT1 slots are exhausted; overflow falls back to all-multicast defaults.
- `icssg_ft3_hsr_configurations()` selects the EtherType offset based on PRP versus HSR, programs FT3 slot 14 for PTP, and configures classifier/gate registers for duplicate PTP and HSR tag handling.

## Dependencies

- Linux `regmap`, `etherdevice`, netdev multicast list APIs, and bit macros.
- ICSSG driver state and HSR/PRP version constants from `icssg_prueth.h`.
- Register offsets are local tables keyed by slice 0/1.

## Integration Points

- ICSSG netdev setup and mode changes call these helpers to program filter behavior according to MAC address, multicast list, promiscuous/allmulti flags, silicon revision, and HSR/PRP offload mode.
- Host and slice MAC address programming must align with classifier DA_P/host filtering expectations in firmware/hardware.
- HSR/PRP timestamp duplication depends on classifier indices and gates configured here.

## Risks

- Slice indices are used directly into `offs[]`; callers must pass only valid slice values.
- FT1 multicast capacity is small; exceeding it intentionally falls back to allmulti, increasing receive load.
- Several register writes use raw constants for classifier/gate behavior; changes in firmware contract or silicon revision can silently break filtering.
- `WARN(slot >= FT1_NUM_SLOTS, ...)` reports invalid FT1 slots but does not return before writing, so invalid callers can still program out-of-range computed offsets.

## Test/Build Signals

- Build coverage comes through ICSSG Ethernet modules that link these exported helpers.
- Runtime signals include correct unicast/broadcast/multicast acceptance, promiscuous mode, allmulti fallback, source-address validation filtering, and HSR/PRP PTP packet duplication behavior.
- Register-level tests should verify both slices and SR1 versus later-revision classifier counts.
