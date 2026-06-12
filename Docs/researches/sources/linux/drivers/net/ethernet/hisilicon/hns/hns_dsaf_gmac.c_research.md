# Research: sources/linux/drivers/net/ethernet/hisilicon/hns/hns_dsaf_gmac.c

## Purpose

This file implements the GMAC backend for HNS MAC control. It programs GMAC registers for enable/disable, speed and duplex, pause frames, frame sizing, MAC address filters, loopback, stats, register dumps, and exposes those operations by filling a `struct mac_driver`.

## Important APIs/Data Structures

- `hns_gmac_config()` allocates and initializes a GMAC `struct mac_driver` for a `struct hns_mac_cb`.
- `g_gmac_stats_string[]` maps EtHTool statistic names to `struct mac_hw_stats` offsets.
- GMAC operation callbacks include `hns_gmac_init()`, `hns_gmac_enable()`, `hns_gmac_disable()`, `hns_gmac_adjust_link()`, `hns_gmac_update_stats()`, `hns_gmac_get_regs()`, and `hns_gmac_wait_fifo_clean()`.
- `struct hns_gmac_port_mode_cfg` from `hns_dsaf_gmac.h` captures selected register-derived port mode fields.
- Register access is through `dsaf_read_dev()`, `dsaf_write_dev()`, `dsaf_set_dev_bit()`, and related field helpers.

## Control Flow

- Configuration enters through `hns_gmac_config()`, which creates a driver object, fills callback pointers, stores MAC id/mode/base address/device pointers, and returns it to the generic MAC layer.
- Reset/init pulses the GE soft reset through `dsaf_dev->misc_op->ge_srst()`, disables RX/TX, disables TX loop packets, configures debug-port unicast matching, enables pad/CRC behavior, enables mode changes, and lowers the TX waterline.
- Link adjustment writes duplex and port-mode fields for 10, 100, or 1000 Mbps; unsupported speeds fail with `-EINVAL`.
- Start/stop actions are simple register operations behind `mac_enable` and `mac_disable`, toggling TX, RX, and RX PCS state.
- Statistics update reads many GMAC hardware counters and accumulates them into `mac_cb->hw_stats`; EtHTool readout copies values by offset from that software stats structure.
- Register dump fills a fixed 96-word array and marks unused tail entries with `0xaaaaaaaa`.

## Dependencies

- `hns_dsaf_mac.h` supplies `struct mac_driver`, `struct hns_mac_cb`, MAC speed/mode enums, and stats structures.
- `hns_dsaf_main.h` supplies the DSAF device, version/mode context, wait limits, and register helper macros.
- `hns_dsaf_gmac.h` supplies GMAC port-mode and duplex enums plus the register-dump count constant.
- GMAC register constants come from the HNS DSAF register definitions included through the listed headers.

## Integration Points

- `hns_mac_init_ex()` in the generic MAC layer selects `hns_gmac_config()` when the resolved MAC mode is below 10G.
- AE start/stop and link adjustment call the generic MAC wrappers, which invoke the callbacks populated here.
- DSAF/MAC stats aggregation relies on `hns_gmac_update_stats()`, `hns_gmac_get_stats()`, `hns_gmac_get_strings()`, and `hns_gmac_get_sset_count()`.
- FIFO drain is used by AE flow-down sequencing before v2 link adjustment.

## Risks

- `hns_gmac_need_adjust_link()` compares `mac_cb->half_duplex == duplex`, while callers pass duplex as full-duplex truth; the naming mismatch is easy to misread.
- The MAC address register builder uses `char` values shifted into `u32`; signedness of `char` can be subtle if not cast before shifts.
- Stats are accumulated from hardware registers without explicit locking; concurrent diagnostic reads may observe partially updated counters.
- Promiscuous/unicast-match changes are only applied for debug ports at the GMAC level, while service-port behavior relies on DSAF TCAM programming.
- FIFO wait uses a polling timeout; hardware that never idles surfaces as `-EBUSY` during drain-sensitive operations.

## Test/Build Signals

- Build signal: `hns_gmac_config()` must fill all callbacks later assumed by `hns_dsaf_mac.c`, especially init, enable/disable, stats, register dump, and frame length configuration.
- Link signal: requested 10/100/1000 speeds should map to GMAC register modes `0x6`, `0x7`, and `0x8`.
- Diagnostic signal: `hns_gmac_get_regs_count()` returns `ETH_GMAC_DUMP_NUM`, matching the 96 register slots filled by `hns_gmac_get_regs()`.
- Stats signal: the number of GMAC strings must match the values emitted by `hns_gmac_get_stats()`.
