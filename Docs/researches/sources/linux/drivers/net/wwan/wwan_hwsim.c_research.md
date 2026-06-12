# Research: sources/linux/drivers/net/wwan/wwan_hwsim.c

## Purpose
This file implements a WWAN hardware simulator for testing the WWAN core. It creates simulated WWAN parent devices, optional netdev link ops, AT character ports with a simple echo/OK emulator, optional NMEA GNSS ports, and debugfs controls to create or destroy devices and ports.

## Important APIs/data structures
`struct wwan_hwsim_dev` stores simulator device identity, Linux device, deletion work, debugfs files, port lock/list, and port index. `struct wwan_hwsim_port` stores port identity, parent pointer, WWAN port pointer, deletion work, debugfs dir, and per-emulator state for AT parsing or NMEA timer. The simulator registers `wwan_hwsim_wwan_rtnl_ops` for netdev creation and `wwan_hwsim_at_emul_port_ops`/optional NMEA ops for ports.

## Control flow
Module init validates the `devices` parameter, creates a workqueue/class/debugfs root, then creates initial simulated devices with AT ports and optional NMEA port. AT TX parses input bytes looking for `AT...<CR>` commands, echoes input, appends `OK`, and injects output via `wwan_port_rx`. NMEA mode starts a timer that emits GGA/RMC sentences once per second. Debugfs write handlers queue deletion work to avoid deadlocks while removing debugfs files.

## Dependencies
It depends on WWAN core APIs, Linux class/device/debugfs/workqueue/timer/SKB/list/spinlock APIs, netdevice setup, optional GNSS support through WWAN NMEA ports, and ARP constants for netdev type setup.

## Integration points
It exercises `wwan_create_port`, `wwan_remove_port`, `wwan_port_rx`, and `wwan_register_ops`. It provides a testable producer for WWAN char ports and netdev links without hardware.

## Risks
Deletion paths must coordinate list removal, debugfs removal, work cancellation, and WWAN port/device unregister without deadlocking. The AT parser is intentionally minimal and not fully V.250 compliant. Initial device creation can partially succeed before later port creation fails.

## Test/build signals
Signals include module load creating the requested number of devices, debugfs `devcreate`, `destroy`, and `portcreate` controls working, AT ports echoing commands with OK responses, optional NMEA data appearing once per second, netdev links created via WWAN rtnetlink, and clean module unload.
