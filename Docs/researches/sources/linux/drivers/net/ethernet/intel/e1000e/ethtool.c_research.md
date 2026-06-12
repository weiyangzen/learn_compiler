# Research: sources/linux/drivers/net/ethernet/intel/e1000e/ethtool.c

## Purpose
`ethtool.c` implements the e1000e driver's user-facing ethtool control and diagnostics surface. It reports link settings, registers, EEPROM contents, driver info, ring sizes, pause settings, coalescing, stats, private flags, RSS hash fields, EEE, timestamp capabilities, WoL, LED identification, and online/offline self-tests.

## Important APIs/Data Structures
- `struct e1000_stats` maps ethtool statistic names to either `struct e1000_adapter` fields or `struct rtnl_link_stats64` fields.
- `e1000_gstrings_stats`, `e1000_gstrings_test`, and `e1000e_priv_flags_strings` define visible ethtool string sets.
- `e1000_ethtool_ops` is the exported operation table installed by `e1000e_set_ethtool_ops()`.
- Link APIs include `e1000_get_link_ksettings()`, `e1000_set_link_ksettings()`, and helper `e1000_set_spd_dplx()`.
- EEPROM APIs include `e1000_get_eeprom_len()`, `e1000_get_eeprom()`, and `e1000_set_eeprom()`.
- Diagnostic helpers include register, EEPROM, interrupt, loopback, and link tests, plus descriptor-ring setup/cleanup for loopback.

## Control Flow
Read-only ethtool requests usually gather values from `struct e1000_adapter`, `struct e1000_hw`, netdev stats, or MMIO/PHY registers and return them directly. Mutating operations generally validate requested capabilities, acquire the `__E1000_RESETTING` state bit where needed, update adapter or hardware settings, and reset or reinitialize the device if running.

Self-test control is split between online and offline modes. Offline tests close the netdev if necessary, save link settings, run register, EEPROM, interrupt, loopback, and link tests with resets between phases, then restore settings and reopen the device. Online tests skip destructive diagnostics and only run the link test. Loopback testing allocates temporary Tx/Rx rings, programs descriptors and loopback mode according to media/chip family, sends known frames, validates received patterns, cleans up loopback, and frees DMA resources.

## Dependencies
This file includes Linux netdevice, interrupt, ethtool, PCI, slab, delay, vmalloc, and runtime PM headers, then `e1000.h`. It depends on generic driver entry points such as `e1000e_down()`, `e1000e_up()`, `e1000e_reset()`, `e1000e_reinit_locked()`, resource setup/free helpers, interrupt capability helpers, AMT ownership helpers, PTP state, and PHY/NVM operation tables. It uses constants and descriptors from `defines.h`, `hw.h`, and `e1000.h`.

## Integration Points
`e1000e_set_ethtool_ops()` attaches `e1000_ethtool_ops` to a `net_device`, allowing user-space ethtool commands to drive these functions. The file integrates with the hardware abstraction through `adapter->hw` operation tables, with netdev lifecycle through open/close/up/down/reset helpers, with PCI DMA APIs for test rings, with runtime PM for LED identification, and with the PTP clock through `get_ts_info`.

## Risks
Many handlers touch live hardware and can disrupt traffic. Ring resizing must avoid freeing structures still referenced by MSI-X interrupt handlers, which is why temporary rings are allocated and swapped carefully. EEPROM writes are persistent and require magic validation, read/modify/write for odd byte ranges, checksum updates, and read-only-NVM checks. Diagnostic tests manipulate interrupts, loopback modes, PHY registers, and DMA mappings; failures in cleanup can leave the device misconfigured. Link setting changes must respect SoL/IDER reset blocks and MDI/MDI-X restrictions.

## Test/Build Signals
Build signals include successful compilation against the current kernel ethtool API, especially `kernel_ethtool_ringparam`, `kernel_ethtool_coalesce`, `kernel_ethtool_ts_info`, and `struct ethtool_keee`. Runtime signals include correct `ethtool -i`, `-k` adjacent timestamp reporting, `-S` stats, `-g/-G` ring changes, `-c/-C` coalescing, `-s` link settings, `-e/-E` EEPROM access, `-p` LED blink, `-s wol` behavior, `--show-eee/--set-eee`, and `ethtool -t` online/offline diagnostics.
