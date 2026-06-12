# Research: sources/linux/drivers/net/ethernet/qlogic/netxen/netxen_nic_ethtool.c

## Purpose
- Implements NetXen ethtool operations for driver information, link settings, register dumps, EEPROM reads, ring sizing, pause parameters, self-tests, stats, Wake-on-LAN, interrupt coalescing, and firmware dump control/extraction.
- Presents adapter and firmware state to userspace while routing supported settings back through firmware commands or register writes.

## Important APIs/Data Structures
- `struct netxen_nic_stats` maps ethtool statistic names to offsets in `struct netxen_adapter`.
- Static arrays define stats strings and self-test names.
- Link APIs are `netxen_nic_get_link_ksettings()` and `netxen_nic_set_link_ksettings()`.
- Ring APIs are `netxen_nic_get_ringparam()`, `netxen_validate_ringparam()`, and `netxen_nic_set_ringparam()`.
- Diagnostics and reporting include `netxen_nic_get_regs()`, `netxen_nic_diag_test()`, `netxen_nic_get_ethtool_stats()`, and string/set-count helpers.
- Dump APIs include `netxen_get_dump_flag()`, `netxen_set_dump()`, and `netxen_get_dump_data()`.
- `netxen_nic_ethtool_ops` registers the complete callback table.

## Control Flow
- Driver info reads driver version, firmware version registers, and PCI bus name.
- Link settings branch on GBE versus XGBE, board type, hardware revision, module type, running state, and link-event support before converting legacy supported/advertising masks to link modes.
- Link setting changes are supported only for GBE with firmware link configuration capability, then restart the netdev if it is running.
- Register dumps collect firmware, PEG, interrupt, TX, RDS, and SDS register values only when the adapter is up.
- Ring setting validates requested sizes to min/max powers of two, updates adapter counts, and resets context when sizes change.
- Pause settings read or modify GBE/XGBE flow-control registers directly.
- Firmware dump controls enable/disable capture, force dump/reset, set capture mask levels, and copy template plus captured dump data to userspace before freeing the capture buffer.

## Dependencies
- Depends on `netxen_nic.h` and `netxen_nic_hw.h` for adapter fields, board constants, CRB/register macros, firmware commands, and flow-control bit helpers.
- Uses Linux ethtool callback structures, PCI helpers, netdev operations, EEPROM access, and kernel logging.
- Calls cross-file functions such as `nx_fw_cmd_set_gbe_port()`, `netxen_rom_fast_read_words()`, `netxen_nic_reset_context()`, `netxen_config_intr_coalesce()`, and `nx_dev_request_reset()`.

## Integration Points
- Exported `netxen_nic_ethtool_ops` is assigned to the netdev by the main driver.
- Stats come from `adapter->stats`, which is updated by TX/RX paths.
- Ring changes and link setting changes integrate with firmware context and netdev open/stop paths.
- Firmware dump callbacks integrate with minidump setup and reset handling.

## Risks
- Link reporting contains many board/revision special cases; an unrecognized board returns `-EIO`.
- Ring resize rejects P2 and mini RX rings, then resets context; failures can disrupt traffic if not handled by callers.
- Register dump length is fixed, so adding collected registers requires updating the count.
- Dump extraction frees `md_capture_buff` and clears readiness after one read, so userspace gets one shot per captured dump.
- Pause control writes hardware registers directly and depends on correct port bounds and port type.

## Test/Build Signals
- Build signal is successful initialization of `struct ethtool_ops` with the kernel's current callback signatures.
- Runtime signals include working `ethtool -i`, `ethtool -k/-S/-g/-G/-a/-A`, EEPROM reads, self-tests, coalescing get/set on P3, WOL get/set, and firmware dump extraction.
- Tests should cover link reporting for GBE/XGBE/SFP boards, ring resize reset, unsupported P2 operations, invalid dump flags, and adapter-down register dump behavior.
