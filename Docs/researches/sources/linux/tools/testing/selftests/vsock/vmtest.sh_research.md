# Research: sources/linux/tools/testing/selftests/vsock/vmtest.sh

## Purpose
This Bash script orchestrates vsock selftests inside a virtme-ng VM, including host/guest client-server tests and namespace-mode scenarios for global/local CID behavior.

## Important APIs/Data Structures
Configuration is held in shell variables such as `BUILD`, `QEMU`, `KERNEL`, `INITRD`, `VMADDR_CID`, counters for pass/fail/skip, and arrays of requested tests. Major helpers include `vm_start()`, `vm_ssh()`, listener wait functions, `vm_vsock_test()`, `host_vsock_test()`, `run_shared_vm_tests()`, and `run_ns_tests()`.

## Control Flow
Argument and dependency checks run first, optionally building `vsock_test`. The script starts a virtme-ng VM with manually configured networking and forwarded control ports, waits for SSH and listeners, then dispatches requested shared-VM and namespace tests. Namespace tests create host/guest namespaces, configure vsock namespace mode, run direction-specific client/server combinations, validate expected successes/failures, and clean up.

## Dependencies
Runtime dependencies include `virtme-ng`, `busybox-static`, QEMU, `socat`, SSH, namespace-capable kernels, vsock support, and the generated `vsock_test` binary.

## Integration Points
It is the `TEST_PROGS` entry from the vsock Makefile and invokes the shared vsock binary on both host and guest. It also relies on virtme-ng kernel boot semantics and forwarded SSH/control ports.

## Risks
Failures can come from VM boot timing, port collisions, missing namespace support, stale pidfiles, or kernel support gaps rather than vsock regressions. The namespace naming convention matters: namespace tests are expected to use the `ns_` prefix.

## Test/Build Signals
The script maintains pass/fail/skip counters and prints host/guest logs. Dependency checks, VM dmesg warning/oops checks, listener waits, and command exit codes are the primary signals.
