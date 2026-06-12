# Research: sources/linux/tools/testing/selftests/drivers/net/netconsole/netcons_torture.sh

## Purpose
This shell selftest stress-tests dynamic netconsole configuration under concurrent churn. It repeatedly emits kernel messages, toggles a configured netconsole target, creates and deletes extra targets, and flaps the source interface to exercise locking, lifetime, and error paths that are most useful under LOCKDEP, KASAN, and kmemleak.

## Important APIs/data structures
The script uses `NETCONS_CONFIGFS`, `NETCONS_PATH`, `SRCIF`, `MSG`, `TARGET`, and `EXIT_STATUS` from `../lib/sh/lib_netcons.sh`. Local helpers are `create_and_delete_random_target`, `toggle_netcons_target`, and `toggle_iface`. It fixes netconsole format to `extended` and IP mode to IPv6.

## Control flow
It loads `netdevsim` and `netconsole`, validates dependencies, configures printk levels, installs `cleanup`, creates the test network and a dynamic target, then runs `ITERATIONS` rounds. Each round writes ten `/dev/kmsg` messages. Every 30, 50, and 70 iterations it concurrently toggles the main target, creates/deletes temporary targets, or flaps the interface.

## Dependencies
It depends on configfs netconsole support, `/dev/kmsg`, `ip`, `modprobe`, and the netconsole shell library. The test requires permissions to modify `/proc/sys/kernel/printk`, configfs, and network interfaces.

## Integration points
The file integrates with the drivers/net selftest netconsole library rather than standalone kselftest harness functions. Its observable integration target is the kernel netconsole dynamic-target configfs ABI.

## Risks
The test intentionally races configfs writes, target removal, and interface state changes, so transient write failures are tolerated in some paths. Failures may depend on timing, kernel debug options, and whether background jobs finish before cleanup.

## Test/build signals
Success is the script exit status from `EXIT_STATUS`; the main value is absence of kernel warnings, lockdep splats, leaks, or sanitizer reports while the shell loop exits cleanly.
