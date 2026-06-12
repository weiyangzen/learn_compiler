# Research: sources/linux/net/batman-adv/Kconfig

## Purpose
`Kconfig` defines build-time configuration options for the B.A.T.M.A.N. advanced mesh networking subsystem and optional features such as BATMAN V, bridge loop avoidance, distributed ARP, multicast optimization, debugging, and tracing.

## Important APIs/Data Structures
The important symbols are `BATMAN_ADV`, `BATMAN_ADV_BATMAN_V`, `BATMAN_ADV_BLA`, `BATMAN_ADV_DAT`, `BATMAN_ADV_MCAST`, `BATMAN_ADV_DEBUG`, and `BATMAN_ADV_TRACING`. These symbols control object inclusion in the Makefile and conditional code in headers like `bat_v.h`.

## Control Flow
Kconfig has no runtime control flow. It controls whether the module is built, whether BATMAN V support is compiled, and which feature object files participate. Dependency expressions prevent invalid built-in/module combinations with `CFG80211` and `BRIDGE` for BATMAN V and multicast.

## Dependencies
`BATMAN_ADV` selects `CRC32`. BLA depends on `INET` and selects `CRC16` and `NET_CRC32C`. DAT and multicast depend on `INET`; tracing depends on `EVENT_TRACING`.

## Integration Points
The Makefile consumes these symbols to include `bat_v.o`, `bat_v_elp.o`, `bridge_loop_avoidance.o`, DAT, multicast, log, and trace objects. Source headers use `CONFIG_BATMAN_ADV_BATMAN_V` to provide real or stub APIs.

## Risks
Incorrect dependencies can create link failures, especially when built-in BATMAN-adv calls into module-only cfg80211 or bridge code. Default-enabled optional features increase build surface and need matching Makefile entries.

## Test/Build Signals
Build matrices should include BATMAN_ADV as module and built-in, BATMAN V on/off, BLA/DAT/MCAST on/off, debug/tracing on/off, and cfg80211/bridge as module versus built-in to validate dependency constraints and object inclusion.
