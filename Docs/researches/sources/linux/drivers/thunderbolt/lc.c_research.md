# Research: sources/linux/drivers/thunderbolt/lc.c

## Purpose
`lc.c` implements Thunderbolt link-controller helper operations. It reads link-controller metadata, configures lane/port/XDomain state for power management, resets downstream ports, starts lane initialization after sleep, checks CLx and USB/xHCI state, controls internal xHCI connection, programs wake/sleep bits, manages DisplayPort sink allocation on Thunderbolt 3, and forces LC power for authentication flows.

## Important APIs/Data Structures
- `tb_lc_read_uuid()` reads switch UUID fuse registers from the LC capability.
- `read_lc_desc()` and `find_port_lc_cap()` locate per-port LC register blocks based on `TB_LC_DESC` fields and physical port mapping.
- Port configuration APIs are `tb_lc_configure_port()`, `tb_lc_unconfigure_port()`, `tb_lc_configure_xdomain()`, and `tb_lc_unconfigure_xdomain()`.
- Power/link helpers include `tb_lc_reset_port()`, `tb_lc_start_lane_initialization()`, `tb_lc_is_clx_supported()`, `tb_lc_set_wake()`, `tb_lc_set_sleep()`, `tb_lc_lane_bonding_possible()`, and `tb_lc_force_power()`.
- Thunderbolt 3 USB/xHCI helpers are `tb_lc_is_usb_plugged()`, `tb_lc_is_xhci_connected()`, `tb_lc_xhci_connect()`, and `tb_lc_xhci_disconnect()`.
- DP sink helpers are `tb_lc_dp_sink_query()`, `tb_lc_dp_sink_alloc()`, and `tb_lc_dp_sink_dealloc()`.

## Control Flow
Most operations first reject unsupported generations or missing LC capability, derive the per-port LC offset using the descriptor, read the relevant LC register, update a bitfield, and write it back. Port and XDomain configuration set lane-specific bits based on odd/even lane adapter numbers. Downstream reset toggles the DPR bit with a 10 ms delay. Lane initialization sets the SLI bit for non-root generation 2+ switches.

Wake and sleep operations iterate all LC blocks described by `TB_LC_DESC`, updating wake-on-connect/USB4/PCIe/DP bits or setting sleep. xHCI operations are generation-3-only and toggle the LC link request bit. DP sink allocation maps the first and second DP IN ports to sink 0/1, checks whether the sink is unallocated or owned by CM/SW, then writes ownership bits in `TB_LC_SNK_ALLOCATION`.

## Dependencies
This file depends on `tb.h`, Thunderbolt switch/port structures, LC register constants, config-space helpers `tb_sw_read/write()`, route and port predicates, physical link mapping helpers, DP port predicates, and link-width naming/support helpers. It uses sleep/delay helpers for reset timing.

## Integration Points
Switch, port, PM, tunnel, xHCI, DisplayPort, and authorization paths call these helpers to keep hardware LC state in sync with software topology and policy. DP tunnel setup uses sink query/allocation/deallocation. Runtime/system sleep paths use wake/sleep and lane initialization helpers. Authentication and NVM flows can use force-power behavior.

## Risks
- LC offset calculation depends on descriptor fields and physical-port mapping; bad descriptor data can point reads/writes at wrong registers.
- Several unconfigure helpers ignore return values, so teardown failures are logged only indirectly if lower layers warn.
- DP sink deallocation first calls `tb_lc_dp_sink_available()`, whose success means the sink is free or CM-owned; this intentionally prevents clearing firmware-owned sinks but depends on allocation encoding correctness.
- xHCI and USB-plug helpers are generation-3-specific; callers must handle `false`/`-EINVAL` on older or USB4 routers.
- Wake/sleep programming writes every LC block; partial failure leaves some controllers updated and later ones unchanged.

## Test/Build Signals
Build signals include successful compilation with LC register constants and Thunderbolt port helpers. Runtime signals include successful UUID reads, correct port configured/unconfigured bits during topology setup/teardown, downstream reset success on TBT2/TBT3, CLx capability reporting, xHCI connect/disconnect logs, wake/sleep programming across suspend, DP sink allocation logs, and absence of config-space read/write errors.
