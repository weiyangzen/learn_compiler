# Research: sources/linux/drivers/net/ethernet/cavium/liquidio/lio_ethtool.c

## Purpose

`lio_ethtool.c` implements the LiquidIO ethtool interface for PF and VF netdevices. It exposes link settings, FEC, driver information, channel count, ring size, EEPROM-like board information, physical identification LEDs, statistics strings and values, interrupt coalescing, register dumps, private flags, message verbosity, and PTP timestamp capabilities. It also contains the queue reset machinery used by ethtool channel and ring reconfiguration.

## Important APIs and Data Structures

- Two `struct ethtool_ops` tables are defined: `lio_ethtool_ops` for PF/non-VF devices and `lio_vf_ethtool_ops` for CN23XX VFs. `liquidio_set_ethtool_ops()` selects between them.
- `struct oct_intrmod_cfg` carries firmware interrupt moderation settings. This file wraps it in `struct oct_intrmod_resp` for soft-command responses.
- `struct oct_mdio_cmd_resp` wraps MDIO clause 45 command responses used by the physical-identification LED paths on older chips.
- Static string tables define PF stats, VF stats, per-IQ stats, per-DROQ stats, and private flag names. The stats arrays and count functions must stay aligned with data emission order.
- `struct lio`, `struct octeon_device`, `struct octeon_config`, `struct octeon_instr_queue`, and `struct octeon_droq` provide the backing state for all ethtool reads and writes.
- Important local helpers include `lio_reset_queues()`, `lio_23xx_reconfigure_queue_count()`, `lio_irq_reallocate_irqs()`, `octnet_get_intrmod_cfg()`, `octnet_set_intrmod_cfg()`, `oct_cfg_rx_intrcnt()`, `oct_cfg_rx_intrtime()`, and `oct_cfg_tx_intrcnt()`.

## Control Flow

Link settings are reported by `lio_get_link_ksettings()`. It maps firmware link info to ethtool port type, speed, duplex, supported modes, advertised modes, and FEC modes. 25G CN23XX PF devices can query current speed and FEC through `liquidio_get_speed()` and `liquidio_get_fec()`, while VFs only advertise the speed currently reported by firmware link info. `lio_set_link_ksettings()` accepts only supported 10G/25G speed changes on supported CN23XX 25G PF hardware with autoneg disabled and delegates to `liquidio_set_speed()`.

Driver metadata paths are simple. `lio_get_drvinfo()` and `lio_get_vf_drvinfo()` report driver name, firmware version, and PCI bus name. `lio_get_eeprom_len()` and `lio_get_eeprom()` format board name, serial, and board version from `oct_dev->boardinfo`.

Channel count handling starts with `lio_ethtool_get_channels()`, which reports separate Rx/Tx counts for CN6XXX and combined counts for CN23XX PF/VF. `lio_ethtool_set_channels()` validates firmware version, requested combined count, and chip support, marks the interface resetting, stops it if running, calls `lio_reset_queues()`, reopens it if needed, and clears the resetting flag.

Ring size handling follows a similar stop-reset-open pattern. `lio_ethtool_get_ringparam()` reports descriptor maxima and current counts from chip config or live queue objects. `lio_ethtool_set_ringparam()` clamps requested CN23XX descriptor counts, updates config fields, calls `lio_reset_queues()` without changing queue count, and restores old config values on reset failure.

`lio_reset_queues()` is the major reconfiguration path. It waits for pending requests and instruction fetch, turns IO queues off, deletes all NAPI instances, optionally cleans Rx OOM workers and gather lists, deletes old DROQs and IQs, may update PF SR-IOV ring allocation, re-runs chip register setup, recreates base queues, mailbox, IRQs, and IO queues for queue-count changes, informs firmware of the new PF/VF queue count when needed, recreates Linux-facing IO queues through `liquidio_setup_io_queues()`, and rebuilds gather lists and Rx OOM workers.

Physical identification uses `lio_set_phys_id()`. CN66XX toggles a Vitesse PHY GPIO through `octnet_gpio_access()`. CN68XX saves/restores LED MDIO registers through `octnet_mdio45_access()`. CN23XX PF uses `octnet_id_active()` firmware commands, with behavior gated by PHY type and firmware version.

Statistics reporting uses `lio_get_strings()`/`lio_vf_get_strings()` and `lio_get_ethtool_stats()`/`lio_vf_get_ethtool_stats()`. PF stats combine Linux rtnl stats with firmware link/MAC counters and then append per-IQ and per-DROQ counters for active queues. VF stats use a shorter top-level set but append the same per-queue counter groups.

Interrupt coalescing uses firmware soft commands plus direct CSR writes. `lio_get_intr_coalesce()` reads adaptive moderation settings from firmware and reports either adaptive fields or fixed thresholds. `lio_set_intr_coalesce()` validates chip-specific Tx thresholds, sends adaptive moderation settings through `oct_cfg_adaptive_intr()`, then programs fixed Rx time/count and Tx count thresholds when adaptive modes are disabled.

Register dumps are generated as formatted text into the ethtool register buffer. `lio_get_regs_len()` selects fixed buffer sizes for CN23XX PF, CN23XX VF, or CN6XXX. `lio_get_regs()` dispatches to chip-specific CSR/config readers that read queue, interrupt, PCI window, DMA, BAR, and config-space registers.

FEC settings are exposed through `lio_get_fecparam()` and `lio_set_fecparam()`. Only supported 25G subsystem ids participate, and `no_speed_setting` disables the control path.

## Dependencies

- Linux ethtool APIs: link ksettings, FEC, driver info, ring/channel settings, stats, coalescing, EEPROM, physical ID, register dump, private flags, and timestamp info.
- Linux netdev APIs: NAPI lists, real Rx/Tx queue counts, netdev open/stop callbacks, rtnl stats, and feature state.
- LiquidIO core functions from `lio_core.c`: `liquidio_setup_io_queues()`, `lio_setup_glists()`, `lio_delete_glists()`, `setup_rx_oom_poll_fn()`, `cleanup_rx_oom_poll_fn()`, `lio_wait_for_clean_oq()`, speed/FEC helpers, and common control command completion.
- Octeon lower-layer queue and chip infrastructure: `octeon_delete_droq()`, `octeon_delete_instr_queue()`, `octeon_setup_instr_queues()`, `octeon_setup_output_queues()`, `octeon_allocate_ioq_vector()`, `octeon_setup_interrupt()`, chip config macros, CN23XX SR-IOV setup, mailbox setup, CSR read/write helpers, and soft-command handling.

## Integration Points

- `setup_nic_devices()` in `lio_main.c` installs these operations with `liquidio_set_ethtool_ops()` after queue setup and before netdev registration.
- Queue and ring reconfiguration integrates tightly with the open/stop netdev operations from `lio_main.c`; ethtool stops the interface through `ndo_stop()` and restarts through `ndo_open()` if it was running.
- The stats functions depend on `lio_fetch_stats()` in `lio_core.c` periodically refreshing `oct_dev->link_stats`; without that work item, ethtool stats can show stale firmware counters.
- FEC and speed operations are implemented in `lio_core.c`, while this file provides ethtool policy and translation to ethtool bitsets.
- Firmware commands share `octnet_send_nic_ctrl_pkt()` and `octeon_send_soft_command()` with the main netdev operations.

## Risks

- String table ordering and stats emission ordering must remain exactly synchronized. Adding or removing counters in one place without updating count and string functions will corrupt ethtool output.
- Queue reset is high blast-radius: it tears down NAPI, queues, IRQs, mailboxes, gather lists, and firmware queue configuration. Any early return can leave the interface in `LIO_IFSTATE_RESETTING` or with only part of the queue stack rebuilt.
- `lio_irq_reallocate_irqs()` has chip-specific assumptions about PF auxiliary vectors and VF vector counts. A queue-count change can expose IRQ leaks or use-after-free if vector metadata is inconsistent.
- Firmware version comparisons use string comparison for minimum versions such as `1.6.1` and `1.7.1`; that approach is fragile for multi-digit version components.
- Register dump helpers use `sprintf()` into fixed-size buffers selected by chip type. If additional registers are added without increasing lengths, dumps can overflow the intended ethtool buffer.
- Coalescing paths mix firmware adaptive moderation state with direct CSR programming. Failed firmware commands or partial CSR updates can leave reported values inconsistent with hardware.

## Test and Build Signals

- Compile with ethtool support and LiquidIO PF/VF chip conditionals enabled. Build should cover both `lio_ethtool_ops` and `lio_vf_ethtool_ops`.
- Basic runtime checks include `ethtool -i`, `ethtool <dev>`, `ethtool -k`, `ethtool -S`, `ethtool -c`, `ethtool -g`, `ethtool -l`, and `ethtool -d` on supported hardware.
- Reconfiguration tests should run `ethtool -L <dev> combined N` and `ethtool -G <dev> rx N tx N` while the interface is down and while it is up with traffic, then verify Tx/Rx still work.
- Coalescing tests should set fixed Rx/Tx thresholds and adaptive settings, then read them back and watch for firmware errors.
- 25G CN23XX PF hardware should test `ethtool --show-fec`, `ethtool --set-fec`, and speed setting paths, including unsupported firmware behavior.
- SR-IOV test signals include changing PF channel counts with and without VFs enabled and checking that firmware queue-count updates reach PF/VF configurations.
