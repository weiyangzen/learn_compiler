# Research: sources/linux/tools/testing/selftests/drivers/net/hw/nk_netns.py

## Purpose
This is a small selftest for `NetDrvContEnv`, the netkit-backed container environment. It verifies that the environment can forward IPv6 traffic between the remote system, the physical NIC, and the netkit network namespace.

## Important APIs and Data Structures
The test uses `NetDrvContEnv` for topology setup and teardown, `ksft_run()` / `ksft_exit()` for kselftest orchestration, and `cmd()` for invoking ping either on the remote host or inside the created namespace.

## Control Flow
`main()` enters `NetDrvContEnv`, which creates a netkit pair, configures IPv6 routes, and attaches the forwarding BPF program. `test_ping()` requires IPv6, then pings the netkit guest IPv6 address from the remote host and pings the remote IPv6 address from within the test namespace.

## Dependencies
The test depends on IPv6 connectivity, `LOCAL_PREFIX_V6` in the driver-test environment, netkit support, TC BPF support, and the `nk_forward.bpf.o` object loaded by the environment class.

## Integration Points
It is both a test consumer and validation point for `NetDrvContEnv` in `lib/py/env.py`. A failure here indicates a broader problem with tests that rely on the same netkit container path, including queue lease tests.

## Risks
Because it is a connectivity smoke test, it does not isolate whether failures come from netkit creation, route setup, BPF redirect configuration, remote reachability, or namespace command execution. It only runs IPv6, matching the current `NetDrvContEnv` design.

## Test and Build Signals
Passing output is two successful one-packet pings. Skips occur when IPv6 or `LOCAL_PREFIX_V6` requirements are not met. No build step is involved beyond the BPF object required by the environment.
