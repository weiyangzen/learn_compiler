# Research: sources/linux/tools/testing/selftests/drivers/net/lib/sh/lib_netcons.sh

## Purpose
This shell library supports netconsole selftests by creating netdevsim-backed source/destination interfaces, configuring IP connectivity, creating dynamic netconsole targets in configfs, listening for UDP console packets, validating received messages and userdata, and cleaning up test state.

## Important APIs and Data Structures
Global variables define source/destination interface names and IPs, target port, expected message, userdata key/value, netconsole configfs paths, namespace name, and randomized netdevsim IDs. Functions include `set_network()`, `create_dynamic_target()`, `create_cmdline_str()`, `listen_port_and_save_to()`, `validate_result()`, dependency checks, target-state waits, and bonding-specific cleanup helpers.

## Control Flow
Tests source this library, call dependency checks and `set_network()` to create two netdevsim devices linked across a namespace, then create either configfs or command-line netconsole targets. The library can start a namespace `socat` UDP listener, trigger console output in callers, validate the captured file, and remove configfs targets, userdata, netdevsim devices, namespaces, and printk settings on cleanup.

## Dependencies
It depends on root privileges, `socat`, `ip`, `udevadm`, optional `taskset`, netdevsim sysfs, configfs netconsole dynamic support, IPv6 support, and generic net selftest `lib.sh`. It also uses `modinfo`, `slowwait`, `wait_local_port_listen`, and `mac_get` from the broader shell harness.

## Integration Points
Netconsole-specific tests source this file to avoid duplicating topology and validation logic. It interfaces with `/sys/kernel/config/netconsole`, `/sys/bus/netdevsim`, kernel printk settings, and network namespace helpers.

## Risks
The library mutates global kernel printk state, configfs targets, netdevsim devices, and namespaces. Cleanup must run even on failure to avoid stale devices or netconsole targets. Fixed documentation IP ranges are checked for conflicts, but concurrent tests could still race on globals such as port 6666.

## Test and Build Signals
Successful use is indicated by received files containing `netconsole selftest` and, for extended format, `key=value`. Skips are emitted for missing root, tools, netdevsim, IPv6, or netconsole configfs support. There is no build artifact; this is sourced by shell tests.
