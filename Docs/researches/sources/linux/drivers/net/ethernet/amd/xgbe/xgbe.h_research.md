# Research: sources/linux/drivers/net/ethernet/amd/xgbe/xgbe.h

## Purpose
- This header is the central private contract for the AMD XGBE 10 Gigabit Ethernet driver. It defines descriptor geometry, DMA/cache policy constants, link/autonegotiation enums, timestamping limits, and the large private state object shared by platform, PCI, MAC, PHY, I2C, descriptor, ethtool, PTP, DCB, self-test, and debugfs code.
- It also provides the driver-wide function-pointer interfaces that let implementation files plug in hardware, PHY, I2C, and descriptor operations without exposing those details through public kernel APIs.

## Important APIs/Data Structures
- Important data structures include `xgbe_packet_data`, `xgbe_ring_desc`, `xgbe_page_alloc`, `xgbe_buffer_data`, `xgbe_ring_data`, `xgbe_ring`, `xgbe_channel`, `xgbe_phy`, `xgbe_i2c`, `xgbe_mmc_stats`, `xgbe_ext_stats`, `xgbe_hw_features`, `xgbe_version_data`, and `xgbe_prv_data`.
- Important operation tables are `xgbe_hw_if`, `xgbe_phy_impl_if`, `xgbe_phy_if`, `xgbe_i2c_if`, and `xgbe_desc_if`; callers initialize them through `xgbe_init_function_ptrs_dev()`, `xgbe_init_function_ptrs_phy*()`, `xgbe_init_function_ptrs_i2c()`, and `xgbe_init_function_ptrs_desc()`.
- The header declares lifecycle and integration APIs such as `xgbe_alloc_pdata()`, `xgbe_config_netdev()`, `xgbe_platform_init()`, `xgbe_pci_init()`, `xgbe_get_netdev_ops()`, `xgbe_get_ethtool_ops()`, timestamp helpers, PTP/PPS helpers, self-test hooks, loopback hooks, and optional debugfs hooks.

## Control Flow
- The file is declarative, but it encodes the driver control model: probe code allocates `xgbe_prv_data`, initializes feature/version state and function tables, configures a netdev, allocates channels/rings, and then runtime traffic flows through `xgbe_channel` NAPI and `xgbe_ring` descriptor state.
- Transmit and receive paths share `xgbe_packet_data` and per-descriptor `xgbe_ring_data`; the `XGBE_GET_DESC_DATA()` macro is the canonical way to map free-running ring indexes onto descriptor metadata.
- Link, PHY, timestamp, I2C, ECC, DCB, RSS, VXLAN, split-header, and debug controls are dispatched through ops tables and prototype declarations rather than direct calls from this header.

## Dependencies
- The header depends on Linux networking, DMA, workqueue, PHY, VLAN, PTP, timestamping, DCB, completion, cpumask, interrupt, ethtool, and list APIs.
- It is coupled to sibling XGBE implementation files that provide the declared functions and fill the operation tables.
- Several APIs are conditional on `CONFIG_PCI`, `CONFIG_AMD_XGBE_DCB`, and `CONFIG_DEBUG_FS`; non-PCI and non-debugfs builds use inline stubs where applicable.

## Integration Points
- `xgbe_prv_data` is the integration hub tying netdev, platform/PCI devices, ACPI, MMIO windows, IRQs, hardware features, rings, channels, PHY/I2C/PTP state, and version quirks together.
- Platform and PCI front ends consume property names and BAR constants from this file; ethtool/DCB/PTP/debugfs/self-test modules consume the declared service hooks and stats structures.
- The descriptor, PHY, and hardware operation tables allow version-specific implementation files to bind hardware behavior while common driver code works through stable function pointers.

## Risks
- This header is coupling-heavy: changing structure fields, descriptor constants, or ops table signatures can break many driver modules at compile time or, worse, alter DMA/runtime behavior.
- Ring counts, buffer alignment, RSS table sizes, timestamp increments, and FIFO/flow-control thresholds are hardware-sensitive constants, so seemingly local edits can produce data corruption, missed interrupts, or broken link negotiation.
- The listed file contains duplicate `xgbe_get_rx_tstamp()` declarations; while identical declarations are usually harmless, they are a maintenance signal that prototype drift should be watched carefully.

## Test/Build Signals
- Build coverage comes from configurations that include AMD XGBE platform and PCI support, plus optional DCB and debugfs combinations.
- Runtime verification signals are ethtool self-tests, MAC loopback hooks, PTP/PPS timestamp paths, RSS/flow-control settings, and normal netdev open/close/transmit/receive exercise.
