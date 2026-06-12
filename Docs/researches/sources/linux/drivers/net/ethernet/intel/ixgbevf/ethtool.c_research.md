# Research: sources/linux/drivers/net/ethernet/intel/ixgbevf/ethtool.c

## Purpose
This file implements `ethtool` support for the `ixgbevf` virtual-function driver. It reports driver/register/ring/link/statistics information, supports ring-size and interrupt-coalescing changes, exposes self-tests, RSS table/key retrieval, and a private `legacy-rx` flag.

## Important APIs/Data Structures
- `ixgbevf_ethtool_ops` is the exported operation table installed by `ixgbevf_set_ethtool_ops()`.
- `struct ixgbe_stats` plus `ixgbevf_gstrings_stats[]` describe global stat names and offsets into either `struct net_device_stats` or `struct ixgbevf_adapter`.
- `ixgbe_gstrings_test[]` defines the self-test names, and `ixgbevf_priv_flags_strings[]` defines the `legacy-rx` private flag.
- `struct ixgbevf_reg_test` plus `reg_test_vf[]` and `register_test_patterns[]` drive offline register validation.
- Ring and coalescing APIs use `struct ethtool_ringparam`, `struct ethtool_coalesce`, queue vectors, and the adapter’s Tx/Rx/XDP ring arrays.

## Control Flow
Read-only ethtool operations fetch values directly from adapter state or registers. `ixgbevf_get_regs()` fills a fixed 45-register snapshot while avoiding EICR reads that would clear interrupt causes. `ixgbevf_get_ethtool_stats()` refreshes adapter stats, copies global stats by table-driven offsets, then appends Tx, XDP, and Rx per-ring packet/byte counters under u64 stats synchronization.

Ring resizing normalizes requested descriptor counts to driver min/max and hardware multiples. If the interface is down, it updates ring counts in place. If running, it allocates temporary cloned rings, sets up resources for the new counts, brings the interface down, swaps the resources into the live rings, and brings the interface back up. It holds `__IXGBEVF_RESETTING` to serialize the operation.

Self-tests set `__IXGBEVF_TESTING`; offline mode closes or resets the device, runs link and register tests, resets again, and reopens if needed. Online mode only runs link test and reports register test as pass. Coalescing updates adapter ITR settings, applies Rx or Tx parameters to each queue vector, and writes EITR. RSS retrieval either reads cached X550 VF RSS state or uses mailbox-locked PF queries for older devices.

## Dependencies
- Includes Linux netdevice, PCI, ethtool, vmalloc, VLAN, and uaccess headers.
- Depends on `ixgbevf.h` for adapter/ring structures, constants, reset/open/close/up/down helpers, stats update, resource allocation/free helpers, mailbox lock, and EITR writer.
- Uses VF register macros and descriptor limits from `defines.h` through `ixgbevf.h`.

## Integration Points
- `ixgbevf_set_ethtool_ops()` attaches this file’s operation table to each netdev during driver setup.
- Ring resizing coordinates with main device lifecycle functions `ixgbevf_down()`, `ixgbevf_up()`, `ixgbevf_open()`, `ixgbevf_close()`, and `ixgbevf_reset()`.
- RSS functions integrate with mailbox helpers for PF-mediated RETA/RSS-key access on older hardware and cached adapter arrays on X550-class VFs.
- The private `legacy-rx` flag modifies `adapter->flags` and triggers reinitialization if changed while running.

## Risks
- Ring resizing has a broad failure surface: temporary resource allocation must be unwound correctly across Tx, XDP, and Rx ring arrays, and live swaps must only happen while the interface is down.
- Offline register tests write VF registers, so they must only run while the device is isolated from normal traffic.
- RSS behavior differs by MAC type; wrong branch selection can either expose stale cached values or perform unsupported mailbox reads.
- Coalescing rejects Tx-specific settings for mixed Rx/Tx vectors; changing vector layout without updating this logic can misreport or misapply ITR.
- Statistics depend on table offsets into structures; field renames or type-size changes require updating `ixgbevf_gstrings_stats[]`.

## Test/Build Signals
- Build coverage should validate the ethtool operation prototypes against the kernel ethtool API in use.
- Runtime validation should cover `ethtool -i`, `-d`, `-g`, `-G`, `-S`, `-c`, `-C`, `-t online`, `-t offline`, RSS retrieval, and toggling `legacy-rx`.
- Ring-size tests should run both while the interface is down and while it is passing traffic, including configurations with XDP queues.
- Failure-path tests should simulate allocation errors or removed hardware where possible and confirm reset/testing bits are cleared.
