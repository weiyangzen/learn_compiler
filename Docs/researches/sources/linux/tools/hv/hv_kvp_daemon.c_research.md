# Research: sources/linux/tools/hv/hv_kvp_daemon.c

## Purpose

`hv_kvp_daemon.c` implements the Hyper-V Key-Value Pair userspace daemon for guest/host data exchange, OS metadata reporting, IP configuration retrieval, and host-requested network configuration.

## Important APIs and Data Structures

- `struct kvp_record` and `struct kvp_file_state` maintain persistent key/value pools under the daemon state directory.
- Pool helpers include lock, file update, memory sync, add/modify/delete/get/enumerate operations.
- OS/network helpers gather release, hostname/domain, interface, MAC, IP, subnet, gateway, DNS, and DHCP data.
- `kvp_set_ip_info()` writes ifcfg and NetworkManager keyfile-style configs and invokes `hv_set_ifconfig`.
- The main loop exchanges `struct hv_kvp_msg` records with `/dev/vmbus/hv_kvp`.

## Control Flow

Startup parses daemon/debug options, optionally daemonizes, caches OS and FQDN data, initializes persistent pools, opens `/dev/vmbus/hv_kvp`, and registers with the kernel. The poll/read loop receives host or kernel requests, decodes operation and pool, dispatches to pool storage or network information/configuration handlers, sets `hv_msg->error`, and writes the response back. Read failures reopen the device and re-register.

## Dependencies

The daemon depends on Linux Hyper-V UAPI headers, `/dev/vmbus/hv_kvp`, syslog, POSIX file locking and polling, network interface/ioctl/address APIs, resolver APIs, and external helper scripts installed under the Hyper-V KVP libexec path.

## Integration Points

It is built and installed by `tools/hv/Makefile`. It interacts with the kernel Hyper-V KVP driver through the vmbus device node, with host KVP clients through the kernel protocol, with persistent pool files under the shared state directory, and with distro network configuration via helper scripts.

## Risks

This daemon spans persistent storage, host input, and network configuration, so input validation and file path sizing are critical. Distro-specific behavior is delegated to helper scripts that may not match every system. Reopening on short reads preserves service availability but can hide repeated protocol mismatches in logs.

## Test and Build Signals

Build success verifies Hyper-V UAPI compatibility. Runtime signals include syslog startup, successful pool initialization, registration with `/dev/vmbus/hv_kvp`, correct host GET/SET/ENUMERATE responses, generated network config files for IP injection, and helper-script execution results.
