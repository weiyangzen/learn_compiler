# Research: sources/linux/tools/testing/selftests/net/bpf_offload.py

## Purpose
This Python selftest validates BPF offload behavior with `netdevsim`. It exercises TC and XDP offload attach/detach, error extack messages, device binding, pinned programs/maps, namespace reporting, map operations, multi-program XDP, and multi-device ASIC reuse constraints.

## Important APIs/Data Structures
Important globals track created devices, pinned files, namespaces, base BPF programs/maps, logging, and extack handling. Classes `DebugfsDir`, `BpfNetdevSimDev`, and `BpfNetdevSim` wrap debugfs netdevsim state and netdevice operations. Helper functions wrap `bpftool`, `ip`, `tc`, `ethtool`, command logging, pinning, map/prog list waiting, and extack validation.

## Control Flow
The script checks root, tools, netdevsim/debugfs availability, compiled sample objects, extack support, and namespace creation. A large `try` block then creates simulated devices and sequentially runs TC offload, XDP offload, replacement, failure, MTU, cross-device, pinned object, namespace, map, and ASIC-sharing scenarios. `finally` removes devices, namespaces, and pinned files.

## Dependencies
It requires root, Python 3, `bpftool`, `ip`, `tc`, `ethtool`, `modprobe`, mounted debugfs, netdevsim, sample BPF objects, and `lib.py` netdevsim wrappers.

## Integration Points
The top-level net Makefile lists it as a test program. `bpf.mk` must build `sample_ret0.bpf.o` and `sample_map_ret0.bpf.o` before runtime.

## Risks
This is highly environment-sensitive and mutates `/sys/fs/bpf`, debugfs, netdevsim devices, and namespaces. Many checks depend on exact extack strings and bpftool JSON schemas.

## Test/Build Signals
Progress prints each `start_test()` label. Final success prints `bpf_offload.py: OK`. Failures print `FAIL:` with a stack trace; unsupported prerequisites print `SKIP:`.
