# Research: sources/linux/drivers/net/netdevsim/dev.c

## Purpose
Main netdevsim device and devlink implementation. It models devlink resources, params, regions, traps, reload, flash update, ports, eswitch modes, rate objects, debugfs controls, and per-device lifecycle for simulated networking hardware.

## Important APIs/Data Structures
Core structures include `struct nsim_dev`, `struct nsim_dev_port`, `struct nsim_vf_config`, `struct nsim_trap_data`, `struct nsim_trap_item`, and the local `struct nsim_rate_node`. The central operations table is `nsim_dev_devlink_ops`, with callbacks for eswitch mode, reload, info, flash update, traps, policers, rates, and drop counters. Public driver hooks are `nsim_drv_probe()`, `nsim_drv_remove()`, `nsim_drv_port_add()`, `nsim_drv_port_del()`, `nsim_drv_configure_vfs()`, `nsim_dev_init()`, and `nsim_dev_exit()`.

## Control Flow
Probe allocates a devlink instance, initializes simulated device defaults and VF config storage, registers devlink, resources, params, dummy region, traps, debugfs, FIB, health, BPF, psample, hwstats, and PF ports. Port addition registers a devlink port, optional PF resource or VF rate leaf, creates debugfs entries, creates the netdevsim netdevice, and links the port into the device list. Reload down destroys runtime state; reload up recreates it unless debugfs failure knobs reject the operation. Eswitch switchdev mode creates VF ports for configured VFs; legacy mode removes VF ports and rate nodes. Trap work periodically generates synthetic UDP packets for running ports and reports enabled devlink traps. Remove tears down runtime state, BPF, debugfs, params, resources, devlink, VF configs, and locks.

## Dependencies
The file depends on devlink, debugfs, rtnl/devlink locking, netdevice creation helpers in other netdevsim files, FIB/health/hwstats/psample/udp tunnel helper modules, BPF hooks when built, random data generation, flow-action cookies, and workqueue-based trap reporting.

## Integration Points
`bus.c` calls the probe/remove/port/VF functions. `bpf.c`, `ethtool.c`, and other netdevsim feature files attach to structures initialized here. Userspace interacts through devlink commands, debugfs files under the netdevsim directory, and sysfs bus controls. The created `struct netdevsim` netdevices are the visible network interfaces for tests.

## Risks
The file deliberately exposes many failure and timing knobs, so tests must reset debugfs state between scenarios. Devlink lock ordering is important around reload, traps, VF configuration, and debugfs `max_vfs` writes. Trap reporting runs periodically and must be canceled before unregistering traps. Switchdev/VF transitions destroy and recreate ports, so stale references in tests can break. The simulated resource limits do not imply real hardware behavior.

## Test/Build Signals
Runtime signals include devlink device registration, visible devlink resources/params/regions/traps, debugfs directories per device and port, firmware flash progress notifications when enabled, successful reload down/up, switchdev mode creating VF ports, devlink rate debugfs values changing, trap counters incrementing, and cleanup without WARNs during bus device removal.
