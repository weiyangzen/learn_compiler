# Research: sources/linux/tools/testing/selftests/net/busy_poll_test.sh

## Purpose
This script validates busy-poll receive behavior using linked `netdevsim` devices and the generated `busy_poller` helper. It transfers a random file over TCP and compares checksums under normal busy-poll, IRQ deferral suspend timeout, and NAPI threaded busy-poll modes.

## Important APIs/Data Structures
It defines random netdevsim ids, sysfs control paths for netdevsim device creation/linking, server/client namespace names, IPs, busy-poll parameters, IRQ deferral values, and NAPI threaded mode constants. It uses `wait_local_port_listen` from `lib.sh`.

## Control Flow
The script loads netdevsim, creates two simulated devices, moves them into server/client namespaces, configures addresses, links their queue endpoints through netdevsim sysfs, and runs `test_busypoll()` three ways. Each run creates random input, launches `busy_poller` in the server namespace, sends data with `socat`, waits, and compares MD5 hashes. It then unlinks/deletes devices, namespaces, and unloads netdevsim.

## Dependencies
It requires root, netdevsim module/sysfs, udevadm, ethtool, `busy_poller`, socat, md5sum, dd, network namespaces, and TCP.

## Integration Points
The top-level net Makefile builds `busy_poller` through YNL variables and lists this shell script in `TEST_PROGS`.

## Risks
Cleanup is manual on each failure path and may leave netdevsim devices if interrupted. Random ids can still collide. The script assumes sysfs write formats for netdevsim link/unlink.

## Test/Build Signals
Pass exits zero after all three checksum tests. Failure prints which busy-poll mode failed or a checksum mismatch.
