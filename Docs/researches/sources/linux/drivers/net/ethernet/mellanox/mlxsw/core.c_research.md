# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/core.c

## Purpose

This file is the central runtime implementation of the Mellanox/NVIDIA `mlxsw` switch core. It binds bus-specific transports to model-specific switch drivers, owns devlink registration and reload, routes SKB RX/TX traffic, performs register access through command interface or EMAD packets, manages core traps/events, initializes shared services, and exposes exported helpers used by Spectrum, minimal, PCI, I2C, line-card, thermal, hwmon, and environment code.

## Important APIs/Data Structures

- `struct mlxsw_core` is the main device object. It stores the selected `mlxsw_driver`, bus callbacks, bus private state, bus information, EMAD transaction state, LAG mappings, resource table, port array, linecards, health reporters, environment handle, and driver-private tail storage.
- `struct mlxsw_core_port` wraps a `devlink_port`, local port number, optional line-card association, and model-driver port private pointer.
- `mlxsw_core_bus_device_register()` / `mlxsw_core_bus_device_unregister()` are the top-level device attach/detach entry points used by bus drivers.
- `mlxsw_reg_query()`, `mlxsw_reg_write()`, `mlxsw_reg_trans_query()`, `mlxsw_reg_trans_write()`, and `mlxsw_reg_trans_bulk_wait()` implement synchronous and bulk register access.
- `mlxsw_core_trap_register()`, `mlxsw_core_trap_unregister()`, `mlxsw_core_traps_register()`, and `mlxsw_core_trap_state_set()` combine software listener registration with hardware HPKT trap programming.
- `mlxsw_core_skb_receive()`, `mlxsw_core_skb_transmit()`, and `mlxsw_core_skb_transmit_busy()` bridge core packet dispatch to the bus.
- `mlxsw_devlink_ops` adapts devlink reload, flash update, shared-buffer, trap, policer, and info operations to optional `mlxsw_driver` callbacks.

## Control Flow

- Module initialization registers the line-card auxiliary driver, allocates the shared workqueue `mlxsw_wq`, and allocates the ordered workqueue `mlxsw_owq`. Module exit destroys them in reverse order.
- Device registration first locates a driver by `bus_info->device_kind`. On first load it allocates/registers devlink, then initializes the bus, driver resources, port array, optional LAG mapping, core trap groups, EMAD transport, devlink params, firmware compatibility, linecards, health reporting, hwmon, thermal, environment, and finally the model driver's `init()` callback.
- Device unregister unwinds the same graph in reverse. It contains a special path for failed reloads where only still-registered devlink params/resources/devlink state are released.
- Register access uses command interface during early initialization, then switches to EMAD once the EMAD trap is installed. EMAD access constructs TLV-backed Ethernet management frames, queues transactions by transaction ID, retries on busy/ack/timeouts, copies successful payloads through callbacks, and records firmware-provided error strings when available.
- Incoming SKBs are decoded through `mlxsw_rx_info`. LAG-origin packets are mapped to local ports, trap and mirror reason are matched against the RCU-protected RX listener list, and unmatched packets are dropped.
- Event listeners are implemented as RX listeners that parse EMAD event TLVs and invoke register-event callbacks with a synthetic `mlxsw_reg_info`.
- Firmware flashing is exposed through devlink and through firmware-version validation. When auto-flashing succeeds and reset is supported, registration returns `-EAGAIN` once so the outer wrapper retries after reset.

## Dependencies

- Kernel subsystems: devlink, workqueues, RCU, completions, skbuff, firmware loader, netdevice, tracepoints, spinlocks, mutexes, and module init/exit.
- Local headers: `core.h`, `core_env.h`, `item.h`, `cmd.h`, `port.h`, `trap.h`, `emad.h`, `reg.h`, `resources.h`, and `txheader.h`.
- Firmware flashing depends on `../mlxfw/mlxfw.h` and the MLXFW FSM operations implemented in this file over MCQI/MCC/MCDA registers.
- Register packing/unpacking and command mailbox helpers are provided by `reg.h` and `cmd.h`; the actual transport comes from the selected `struct mlxsw_bus`.

## Integration Points

- Bus drivers call `mlxsw_core_bus_device_register()` after discovering a device and provide `struct mlxsw_bus` operations for init, fini, command execution, SKB transmit, clock reads, and capability flags.
- Model drivers register `struct mlxsw_driver` objects with `mlxsw_core_driver_register()` and supply profile, init/fini, devlink operation callbacks, and optional resource/KVD/PTP behavior.
- devlink userspace reaches this file through reload, info, flash, shared buffer, trap, and resource APIs.
- Upper mlxsw components install traps/events and receive packets via `mlxsw_core_trap_register()` and `mlxsw_core_skb_receive()`.
- Port code links netdevices with devlink ports through `mlxsw_core_port_init()`, `mlxsw_core_cpu_port_init()`, and `mlxsw_core_port_netdev_link()`.

## Risks

- The registration/unwind chain is long and order-sensitive. A missed reverse step can leak devlink state, work, EMAD transactions, linecard state, or bus resources.
- EMAD transaction lifetime crosses TX completion, timeout work, RX processing, completions, RCU freeing, and firmware flashing timeout policy. Changes need careful handling of `active`, `completion`, `timeout_dw`, and `trans_list`.
- Listener lists are RCU-protected but not uniformly locked for search/insert callers; callers are expected to use registration paths during controlled setup/teardown.
- LAG mapping assumes valid MAX_LAG_MEMBERS resources and correct allocation; invalid indices would corrupt the mapping array.
- Devlink reload shares the existing devlink object on reload but allocates on first registration, so reload paths must preserve the allocation/register locking split.
- Error handling around firmware auto-flash intentionally uses `-EAGAIN` as a retry signal, which can be confused with normal transient register failures if reused carelessly.

## Test/Build Signals

- Build signal: successful compilation of `mlxsw_core` with all exported symbols and `module_init()`/`module_exit()` is the first validation.
- Runtime attach signal: bus registration reaches the model driver's `init()` after bus init, EMAD init, health, hwmon, thermal, and environment setup.
- Register-access signal: EMAD traces (`trace_devlink_hwmsg` / `trace_devlink_hwerr`) and retry warnings show whether command/EMAD paths are functioning.
- devlink signal: `devlink info`, reload, flash update, trap configuration, and shared-buffer operations exercise most wrappers in `mlxsw_devlink_ops`.
- Packet signal: trap registration plus received packets matching listeners proves RX dispatch and HPKT programming are synchronized.
