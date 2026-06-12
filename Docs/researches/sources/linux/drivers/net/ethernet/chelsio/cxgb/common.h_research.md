# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb/common.h

## Purpose
This header defines the shared core types, constants, helper macros, and function prototypes for the Chelsio T1 `cxgb` driver. It describes adapter and board capabilities, port/link state, hardware module parameters, driver identity strings, PCI ID helper macros, adapter matching helpers, and the cross-file interfaces used by the T1 driver source files.

## Important APIs/Data Structures
- Driver identity macros include `DRV_DESCRIPTION` and `DRV_NAME`, and `CH_DEVICE` helps construct PCI ID table entries.
- `struct t1_rx_mode` wraps a netdevice for receive-mode helpers such as promiscuous, all-multicast, and multicast-count access.
- Board, terminator, MAC, PHY, pause, and chip revision enums identify supported T1/T2 boards and hardware components.
- `struct sge_params`, `struct chelsio_pci_params`, `struct tp_params`, `struct mc5_params`, and `struct adapter_params` capture hardware/module configuration.
- `struct link_config` stores requested and negotiated speed, duplex, flow control, and autoneg state.
- `struct port_info` binds one netdevice to its MAC, PHY, and link configuration.
- `struct adapter` is the central driver state for registers, PCI device, flags, parameters, SGE/ESPI/TP modules, NAPI, ports, work/timer state, and locks.
- `struct board_info` describes board capabilities, clocks, MDIO wiring, MAC/PHY factories, and descriptive metadata.
- Inline helpers include `t1_is_asic`, `adapter_matches_type`, `t1_is_T1B`, `is_T2`, `vlan_tso_capable`, `for_each_port`, `board_info`, `is_10G`, and `core_ticks_per_usec`.

## Control Flow
This header does not execute runtime logic except small inline predicates. Driver source files instantiate `struct adapter`, fill `adapter_params` and `board_info`, iterate ports with `for_each_port`, check hardware revision with the inline helpers, and call the declared cross-module functions during PCI probe, hardware initialization, interrupt setup, link changes, EEPROM reads, and module teardown.

## Dependencies
- Linux module, netdevice, PCI, ethtool, VLAN, MDIO, CRC32, slab, IO, delay, and PCI ID headers.
- `cphy.h` and MAC/PHY module implementations depend on these common structures.
- Other T1 driver objects listed in the `cxgb` Makefile provide the declared functions.

## Integration Points
- `cxgb2.o` and related source files use `struct adapter` as private netdevice/PCI state.
- PHY implementations use `struct board_info`, MDIO wiring fields, and link callbacks declared here.
- MAC, SGE, ESPI, TP, EEPROM, and interrupt code communicate through the prototypes at the bottom of the file.
- Kconfig/Makefile selection for the T1 driver determines whether the code consuming this header is built.

## Risks
- `struct adapter` is a shared state contract across many compilation units; layout or field semantic changes have broad impact.
- Hardware capability flags are represented in legacy bit positions such as `SUPPORTED_PAUSE`; mismatches with ethtool capability handling can misreport link features.
- `vlan_tso_capable` disables acceleration on T1B only; changing chip revision detection can expose unsupported offloads.
- Board and PHY enum values are used as indexes/identifiers by source files not in this work item, so reordering is unsafe.

## Test/Build Signals
- Compile the `cxgb` driver with and without gigabit support to verify all declarations match implementations.
- Runtime signals include successful PCI ID matching, board-info lookup, hardware module initialization, link negotiation callbacks, interrupt enable/disable, and per-port netdevice registration.
