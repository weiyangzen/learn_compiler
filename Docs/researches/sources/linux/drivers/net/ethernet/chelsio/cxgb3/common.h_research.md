# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb3/common.h

## Purpose

`common.h` is the central shared contract for the T3 `cxgb3` driver. It defines logging, limits, hardware parameter structures, MAC/PHY abstractions, MDIO helpers, adapter capability helpers, and prototypes for hardware, interrupt, link, firmware, MAC, memory, TP, SGE, and PHY operations.

## Important APIs/data structures

Important structures include `mdio_ops`, `adapter_info`, `mc5_stats`, `mc7_stats`, `mac_stats`, `tp_mib_stats`, `tp_params`, `qset_params`, `sge_params`, `mc5_params`, `vpd_params`, `pci_params`, `adapter_params`, `trace_params`, `link_config`, `mc5`, `mc7`, `cmac`, `cphy_ops`, `cphy`, and `addr_val_pair`.

Important macros and enums define max ports, frame sizes, EEPROM size, RSS/TCB/MTU sizes, pause flags, SGE queue dimensions, context types, TP version encoding, PCI variants, chip revisions, MAC directions, PHY loopback directions, PHY interrupt causes, module types, EDC firmware IDs/sizes, and helper macros such as `for_each_port` and `adapter_info`.

Inline helpers include `t3_mdio_read`, `t3_mdio_write`, `cphy_init`, `uses_xaui`, `is_10G`, `is_offload`, `core_ticks_per_usec`, `is_pcie`, and `t3_wait_op_done`.

## Control flow

The header itself has only inline helper flow. `t3_mdio_read` converts negative MDIO returns into an error code and stores `-1` in the output on failure. `cphy_init` populates PHY operation, capability, adapter, description, MDIO address, MMD mask, mode support, and function pointers. The rest of the file defines the call graph shape for adapter prep, link start/change, interrupt handling, firmware load/check, MAC management, MC5/MC7 access, TP configuration/statistics, trace filters, scheduler configuration, SGE context operations, and PHY preparation.

## Dependencies

The file includes Linux kernel, type, delay, hex, netdevice, ethtool, and MDIO headers, plus `version.h` and `adapter.h`. It assumes consumers also include hardware register definitions when using the declared functions.

## Integration points

Nearly every `cxgb3` source file depends on this header. It ties together the adapter private structures from `adapter.h`, the generic PHY/MAC interfaces, hardware initialization, SGE queues, offload controls, and board-specific PHY prep functions such as AEL and AQ100x.

## Risks

Because it is broad, small changes can affect most of the driver. Structure layouts are shared across objects and sometimes mirror hardware or user-visible diagnostics. Capability flags and constants must stay aligned with Linux ethtool and MDIO definitions. The inclusion of `adapter.h` from inside `common.h` creates a deliberate private-header layering rule that should not be inverted.

## Test/build signals

Strong build signals are successful compilation of all `cxgb3-objs` with no type or prototype mismatches. Runtime signals include adapter preparation, PHY initialization, link changes, firmware checks, SGE context setup, MAC stats, TP stats, and offload operations using the shared structures consistently.
