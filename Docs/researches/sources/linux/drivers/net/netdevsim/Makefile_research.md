# Research: sources/linux/drivers/net/netdevsim/Makefile

## Purpose
Build recipe for the netdevsim driver. It selects the core object list for `CONFIG_NETDEVSIM` and conditionally adds feature modules based on kernel configuration.

## Important APIs/Data Structures
The primary make variables are `obj-$(CONFIG_NETDEVSIM)` and `netdevsim-objs`. Core objects are `netdev.o`, `dev.o`, `ethtool.o`, `fib.o`, `bus.o`, `health.o`, `hwstats.o`, `udp_tunnels.o`, and `tc.o`. Optional objects are `bpf.o`, `ipsec.o`, `psample.o`, `psp.o`, and `macsec.o`.

## Control Flow
When `CONFIG_NETDEVSIM` is enabled, kbuild links `netdevsim.o` from the listed object files. `bpf.o` is included only for `CONFIG_BPF_SYSCALL=y`. Other feature objects are added when their config symbols are non-empty: XFRM offload, psample, PSP, and MACsec.

## Dependencies
The file depends on kbuild conventions and kernel config symbols. Its object selection must match declarations and stubs in `netdevsim.h` and the corresponding C files.

## Integration Points
It defines which netdevsim feature surfaces are available to tests. The selected objects provide the bus, devlink, netdevice, ethtool, traffic-control, and optional offload test implementations that the module exposes.

## Risks
Conditional object mismatches can produce unresolved symbols or silently remove expected test coverage. `CONFIG_BPF_SYSCALL` requires `y`, not merely module/non-empty, while other feature checks use `ifneq` on the config value. Adding new netdevsim features requires keeping this aggregation synchronized.

## Test/Build Signals
Build signals are successful linkage of `netdevsim.o` under `CONFIG_NETDEVSIM`, inclusion of `bpf.o` only when BPF syscall support is built in, and optional feature object inclusion matching enabled kernel configs.
