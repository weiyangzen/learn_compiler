# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb/cxgb2.c

## Purpose

`cxgb2.c` is the main PCI and netdev front end for the Chelsio T1 10Gb Ethernet driver. It binds PCI devices, allocates per-port net devices, initializes shared adapter state, connects MAC/PHY/SGE/TP/ESPI modules, implements netdev and ethtool operations, manages adapter open/close lifecycle, handles link reporting, and performs T1B clock/powersave programming.

## Important APIs/Data Structures

- Module parameters: `dflt_msg_enable`, `t1powersave`, and `disable_msi` control logging defaults, T1B clock mode, and MSI usage.
- `cxgb_netdev_ops` wires Linux netdev callbacks to `cxgb_open()`, `cxgb_close()`, `t1_start_xmit()`, stats, RX mode, MII ioctl, MTU, MAC address, feature changes, and optional netpoll.
- `t1_ethtool_ops` exposes driver info, message level, ring parameters, coalescing, EEPROM, pause, link settings, statistics, and register dumps.
- `stats_strings` defines ethtool statistic names for MAC, SGE port stats, interrupt stats, and ESPI counters.
- `init_one()` and `remove_one()` are the PCI probe/remove entry points.
- `cxgb_up()` and `cxgb_down()` manage shared hardware start/stop across all ports.
- `link_start()`, `t1_link_negotiated()`, and `link_report()` coordinate MAC reset, PHY link startup, carrier state, and scheduler speed updates.
- `mac_stats_task()` periodically accumulates MAC counters for devices that need counter-overflow prevention.
- `t1_clock()` and `bit_bang()` reprogram T1B core and memory clock synthesizers through ELMER0 GPO.

## Control Flow

PCI probe enables the device, validates BAR0 memory, sets a 64-bit DMA mask, requests regions, maps MMIO, reads board revision/parameters, initializes locks and delayed work, allocates one `net_device` per board port, attaches features and operation tables, initializes software modules, registers ports, and applies T1B powersave clock mode. Opening the first port enables NAPI, initializes hardware modules if needed, enables checksum offload, clears interrupts, requests a threaded IRQ with optional MSI, starts SGE, and enables interrupts. Each opened port resets/configures its MAC, starts PHY link negotiation, starts its netdev queue, schedules MAC stats if needed, and applies VLAN mode. Closing a port stops its queue, disables NAPI and MAC RX/TX, turns carrier off, cancels stats work when the last port closes, and tears down shared IRQ/SGE/MSI state when no ports remain.

Etthool control flows read common adapter state and delegate to MAC, SGE, TP, ESPI, EEPROM, and link-management helpers. Link-setting changes update `struct link_config` and restart link negotiation if the interface is running. Pause changes either restart autonegotiation or directly reprogram MAC flow control. Register dumps read fixed register blocks from the mapped MMIO range.

## Dependencies

The file includes Linux PCI, netdevice, ethtool, MII, VLAN, DMA, user-access, and workqueue headers plus listed cxgb headers: `cpl5_cmd.h`, `regs.h`, `gmac.h`, `cphy.h`, `sge.h`, `tp.h`, `espi.h`, and `elmer0.h`. Within this work item it depends heavily on `gmac.h`, `espi.h`, `regs.h`, `elmer0.h`, and `sge.c` exports. It also calls common adapter helpers defined outside the listed subset, such as board lookup, hardware/software module initialization, interrupt demultiplexing, EEPROM reads, VLAN/TSO capability checks, and link-management helpers.

## Integration Points

- Linux PCI core enters through `cxgb_pci_driver`.
- Linux netdev core enters through `cxgb_netdev_ops`; transmit goes to `t1_start_xmit()` in `sge.c`.
- Linux ethtool uses `t1_ethtool_ops` for operational tuning and diagnostics.
- MAC implementations are accessed through `struct cmac_ops` from `gmac.h`.
- PHY implementations are accessed through `struct cphy_ops` and MDIO ioctls.
- SGE provides NAPI poll, interrupts, queue sizing, coalescing, VLAN mode, statistics, and start/stop.
- ESPI counters and monitor state are integrated into statistics and hardware setup.
- T1B clock programming uses ELMER0 GPO and the adapter TPI lock.

## Risks

The adapter is multiport but shares hardware, IRQ, SGE, and NAPI state; open/close ordering must preserve the `open_device_map` invariants. `napi_enable()` is called per open, but the NAPI object is adapter-wide. Statistics work cancellation uses a spin-lock synchronization pattern after clearing the port bit, so memory ordering matters. Ring-parameter changes are rejected after `FULL_INIT_DONE`, meaning runtime tuning is intentionally limited. T1B clock programming bit-bangs ELMER0 GPO under the TPI lock and must preserve unrelated GPIO bits.

## Test/Build Signals

Build signals include successful compilation of the PCI driver, netdev ops, ethtool ops, and references to SGE/MAC/PHY/ESPI helpers. Runtime signals include PCI probe registering at least one netdev, open/close cycles without IRQ/MSI leaks, link reports matching physical state, ethtool stats/register/EEPROM reads working, VLAN and TSO feature toggles behaving as expected, coalescing/ring settings validating correctly before full init, and remove path unregistering/freeing all ports without resource leaks.
