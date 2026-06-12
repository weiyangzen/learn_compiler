# Research: sources/linux/net/8021q/Kconfig

## Purpose
This Kconfig file exposes 802.1Q/802.1ad VLAN support and optional dynamic VLAN registration protocols.

## Important APIs/data structures
- `VLAN_8021Q` is the main tristate and builds module `8021q` when modular.
- `VLAN_8021Q_GVRP` depends on VLAN support and selects GARP.
- `VLAN_8021Q_MVRP` depends on VLAN support and selects MRP.

## Control flow
There is no runtime flow. Kconfig selection determines whether VLAN core and module objects compile and whether GVRP/MVRP source files are included.

## Dependencies
GVRP depends on the GARP implementation from `net/802`; MVRP depends on MRP. The main VLAN option depends on standard networking infrastructure elsewhere in the kernel.

## Integration points
The Makefile uses these symbols to build `vlan_core.o`, `8021q.o`, `vlan_gvrp.o`, `vlan_mvrp.o`, and proc support. User-visible configuration determines whether `ip link add type vlan` and legacy VLAN ioctl support are available.

## Risks
Optional protocol symbols are bools, so they are tied to the VLAN build rather than independently modular in this fragment. Missing `select` statements would cause unresolved GARP/MRP references when optional files are compiled.

## Test/build signals
Configuration tests should cover built-in and module VLAN builds, with and without GVRP/MVRP. Build output should show `8021q` as the module name when selected as `M`.
