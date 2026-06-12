# Research: sources/linux/drivers/net/ethernet/intel/igbvf/ethtool.c

## Purpose
This file implements ethtool support for the `igbvf` virtual-function driver. It reports link settings, driver information, register dumps, ring sizes, coalescing, diagnostics, Wake-on-LAN limitations, statistics strings, and per-stat values, while rejecting unsupported VF operations such as EEPROM writes, pause changes, and link mode changes.

## Important APIs/Data Structures
The main exported entry point is `igbvf_set_ethtool_ops`, which installs `igbvf_ethtool_ops` on a `net_device`. `struct igbvf_stats` maps ethtool stat names to offsets inside `struct igbvf_adapter`, with optional base-stat offsets for counters that need subtraction. `igbvf_gstrings_stats` and `igbvf_gstrings_test` define the exposed stat and self-test names.

Key callbacks include `igbvf_get_link_ksettings`, `igbvf_get_regs`, `igbvf_get_ringparam`, `igbvf_set_ringparam`, `igbvf_diag_test`, `igbvf_get_coalesce`, `igbvf_set_coalesce`, `igbvf_get_ethtool_stats`, `igbvf_get_sset_count`, and `igbvf_get_strings`.

## Control Flow
Link settings are decoded directly from the VF `STATUS` register and advertised as fixed 1000baseT full support with autoneg disabled. Register dumps return eight VF-visible registers. Ring changes clamp and align requested counts, serialize with `__IGBVF_RESETTING`, and either store counts while down or bring the device down, allocate temporary replacement rings, swap resources, and bring the device back up.

Diagnostics set the testing bit, perform a link test under the mailbox lock, then clear testing. Coalescing either accepts adaptive modes `2`/`3`, bounded microsecond values, or a near-disabled hardware-safe value for `0`, then writes the current ITR register. Stats update hardware counters and then read values from adapter offsets, subtracting bases where configured.

## Dependencies
The file depends on Linux ethtool, PCI, netdevice, vmalloc, delay, and VLAN headers, plus local `igbvf.h`. It calls runtime functions from `netdev.c`: `igbvf_down`, `igbvf_up`, `igbvf_reinit_locked`, ring resource setup/free, and `igbvf_update_stats`. It also uses mailbox-protected `hw->mac.ops.check_for_link`.

## Integration Points
The PCI probe path in `netdev.c` calls `igbvf_set_ethtool_ops`. User-space `ethtool` commands enter this file through `netdev->ethtool_ops`. Ring resizing integrates with live device reset/down/up paths, and stat collection integrates with hardware counter maintenance in `netdev.c`.

## Risks
Ring resizing must not invalidate ring pointers used by MSI-X ISRs, so the temporary ring copy/swap pattern is important. Coalescing values are stored in driver-specific units and written to memory-mapped ITR registers; bad conversion can produce interrupt storms or high latency. Stats offset arithmetic assumes the layout of `struct igbvf_adapter` and counter widths stay aligned with `igbvf_gstrings_stats`.

## Test/Build Signals
Build signals include the `ethtool_ops` structure matching the kernel API, especially coalesce and link settings signatures. Runtime tests should cover `ethtool -i`, `-k`, `-c/-C`, `-g/-G`, `-S`, `-d`, `-t`, and unsupported operations returning `-EOPNOTSUPP` or `-EINVAL` as expected. Ring resize should be tested while the VF is both up and down.
