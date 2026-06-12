# Research: sources/linux/net/bluetooth/bnep/Kconfig

## Purpose
This Kconfig file defines Bluetooth Network Encapsulation Protocol support and optional BNEP filter features.

## Important APIs/data structures
The relevant symbols are `BT_BNEP`, `BT_BNEP_MC_FILTER`, and `BT_BNEP_PROTO_FILTER`. `BT_BNEP` is a tristate protocol module option, while the filter features are booleans depending on BNEP.

## Control flow
Kconfig enables BNEP only when `BT_BREDR` is available. Selecting `BT_BNEP` selects CRC32 support and allows optional multicast and protocol filtering. The filter booleans compile conditional code paths in `core.c` and `netdev.c`.

## Dependencies
`BT_BNEP` depends on classic Bluetooth support (`BT_BREDR`) and selects `CRC32`, which is used by `bnep_mc_hash()` in `bnep.h`. The submenu is sourced by the parent Bluetooth `Kconfig`.

## Integration points
The BNEP Makefile builds `core.o`, `sock.o`, and `netdev.o` when `BT_BNEP` is enabled. Filter symbols alter both remote filter control handling and local TX filtering.

## Risks
Optional filters change behavior materially. With filters disabled, remote filter requests receive unsupported responses and local filter checks are compiled out. Build coverage should include both enabled and disabled filter configurations.

## Test/build signals
Expected build outputs are `bnep.o` for `BT_BNEP=y/m`, with conditional code included for `BT_BNEP_MC_FILTER` and `BT_BNEP_PROTO_FILTER`. Runtime signals include BNEP module init logging filter support strings when enabled.
