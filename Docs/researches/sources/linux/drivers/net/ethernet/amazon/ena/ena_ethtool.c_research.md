# Research: sources/linux/drivers/net/ethernet/amazon/ena/ena_ethtool.c

## Purpose
`ena_ethtool.c` implements the ENA driver's ethtool interface: statistics export, link settings, interrupt coalescing, ring sizing and LLQ push-buffer controls, RSS hash configuration, channel count changes, tunables, timestamp information, and debug stats dumps.

## Important APIs/data structures
`struct ena_stats` maps ethtool statistic names to offsets in ENA stats structures. `struct ena_hw_metrics` names customer metric counters. Static arrays define global, TX, RX, admin queue, ENI, ENA SRD, and customer metric strings.

The main external entry points are `ena_set_ethtool_ops()`, `ena_get_sset_count()`, `ena_dump_stats_to_buf()`, and `ena_dump_stats_to_dmesg()`. The `ena_ethtool_ops` table wires driver callbacks into the netdev ethtool API.

## Control flow
Stats collection begins with `ena_get_ethtool_stats()`, which calls `ena_get_stats()`. That copies global software stats, optional hardware/customer metrics, per-queue TX/RX stats, XDP TX stats, and admin queue stats. String generation mirrors the same ordering through `ena_get_ethtool_strings()`.

Coalescing callbacks read and update ENA communication-layer interrupt moderation settings, then propagate nonadaptive interval changes into live rings. Ring parameter changes clamp and round requested TX/RX sizes, validate LLQ push state and push buffer length, and call `ena_update_queue_params()` when a reconfiguration is needed.

RSS callbacks translate ethtool flow types and hash fields into ENA admin RSS protocols, update indirect table entries, get/set hash keys, and select Toeplitz or CRC32 hash functions. Channel count changes validate minimum queue count and XDP queue constraints before calling `ena_update_queue_count()`.

## Dependencies
This file depends on Linux ethtool, PCI, and timestamp APIs. It uses ENA shared state from `ena_netdev.h`, XDP helpers from `ena_xdp.h`, PHC index lookup from `ena_phc.h`, and many `ena_com_*` admin/RSS/coalescing/stat APIs.

## Integration points
`ena_netdev.c` calls `ena_set_ethtool_ops()` during netdev setup and uses the stats dump helpers for watchdog/reset diagnostics and debug-area updates. Ring and channel ethtool operations call back into `ena_update_queue_params()`, `ena_update_queue_count()`, and `ena_set_rx_copybreak()` in `ena_netdev.c`. Timestamp info integrates with PHC registration through `ena_phc_get_index()`.

## Risks
Statistic string count and data count must stay in exact lockstep, especially when optional hardware metrics are capability-dependent. Queue stats include XDP TX rings without RX counterparts, so queue iteration must respect `ENA_IS_XDP_INDEX()`. Ring changes may close and reopen the device; validation must prevent unsupported LLQ push sizes or push-mode toggles. RSS indirection uses ENA internal RX queue ids and must convert back to combined queue indexes for ethtool. Hardware metric support can vary by device capability, so unsupported admin commands must return `-EOPNOTSUPP` where expected.

## Test/build signals
Build signal is successful ENA compilation with current ethtool callback signatures. Runtime signals include `ethtool -S` showing matching names and values, `ethtool -c/-C` coalescing round trips, `ethtool -g/-G` ring reconfiguration, `ethtool -x/-X` RSS table/key operations, `ethtool -l/-L` channel count changes, `ethtool --get-tunable/--set-tunable rx-copybreak`, and correct PHC index reporting when PHC is active.
