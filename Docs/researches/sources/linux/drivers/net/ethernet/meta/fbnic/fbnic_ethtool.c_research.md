# Research: sources/linux/drivers/net/ethernet/meta/fbnic/fbnic_ethtool.c

## Purpose
`fbnic_ethtool.c` implements the fbnic `ethtool_ops` surface. It exposes driver/firmware information, register dumps, coalescing, ring parameters, hardware and XDP statistics, RSS configuration, NFC classifier rules, self-tests, channel counts, timestamping, module EEPROM access, pause/FEC/PHY/MAC/RMON stats, tunables, and link extended stats.

## Important APIs/Data Structures
- `struct fbnic_stat` maps ethtool statistic names to offsets and sizes inside fbnic stats structures.
- Static string tables define fixed hardware stats, RXB enqueue/fifo/dequeue stats, per-queue hardware stats, XDP stats, and self-test names.
- Clone helpers (`fbnic_clone_create()`, `fbnic_clone_swap_cfg()`, `fbnic_clone_swap()`, `fbnic_clone_free()`) support live ring/channel reconfiguration.
- RSS helpers handle key size, indirection table size, `get_rxfh`, `set_rxfh`, per-flow hash fields, and static RSS contexts.
- NFC helpers convert ethtool flow specs to/from fbnic action TCAM, MACDA TCAM, and IP TCAM state.
- `fbnic_ethtool_ops` binds all callback implementations and `fbnic_set_ethtool_ops()` installs them on a netdevice.

## Control Flow
Read callbacks usually copy state from `struct fbnic_net` or refresh `struct fbnic_dev` hardware stats before formatting output. Set callbacks validate ethtool input against hardware limits, mutate driver state, and if the netdevice is running reprogram live hardware or perform a controlled down/idle/reconfigure/up sequence using a cloned `fbnic_net`. Self-test always runs the mailbox test and only runs register/MSI-X tests in offline mode. NFC insertion allocates a free action TCAM slot, synchronizes referenced MAC/IP TCAM entries, writes action table values, and programs hardware when running; deletion marks the slot for deletion and unsyncs referenced entries.

## Dependencies
- Linux ethtool, ethtool netlink, netdevice, PCI, IPv6, phylink, timestamping, and RSS/NFC APIs.
- `fbnic.h`, `fbnic_netdev.h`, and `fbnic_tlv.h` for device/netdev state, queue constants, RSS/table helpers, and firmware TLV size limits.
- Firmware APIs for version strings, mailbox self-test, and QSFP EEPROM reads.
- IRQ, CSR, MAC, stats, RSS, TCAM, and Tx/Rx resource helpers defined elsewhere in the driver.

## Integration Points
- Installed by netdevice setup through `fbnic_set_ethtool_ops()`.
- Statistics integrate with `fbnic_hw_stats.c` and per-ring counters from Tx/Rx paths.
- Ring/channel reconfiguration integrates with NAPI vector allocation, queue resources, netdev queue setup, hardware idle waits, and IRQ synchronization.
- RSS and NFC callbacks integrate with RPC classifier hardware and MAC/IP address sync paths.
- Module EEPROM and sensor-adjacent flows use firmware mailbox completions from `fbnic_fw.c`.

## Risks
- Live reconfiguration has a large failure surface: resource allocation, queue idle waits, netdev queue setup, and state swap must preserve counters and restart correctly.
- NFC rule insertion has partial allocation rollback logic for IP/MAC TCAM entries; missed cleanup can leak classifier resources.
- Stats offset casting assumes mapped fields are `u64`-compatible for reported ethtool stats.
- The file contains suspicious duplicated/stray lines in `fbnic_clone_swap()`, `fbnic_get_xdp_queue_stats()`, and `fbnic_get_ts_info()` that may be artifact or syntax/logic hazards in this source snapshot.

## Test/Build Signals
- Build signals include successful compilation of the large `ethtool_ops` initializer against the kernel's ethtool API.
- Runtime validation should cover `ethtool -i`, `-d`, `-c/-C`, `-g/-G`, `-l/-L`, `-x/-X`, `-n/-N`, `-S`, `-t`, timestamp info/stats, module EEPROM by page, pause/FEC stats, and tunable get/set.
- Reconfiguration should be tested both while the interface is down and while traffic is running.
