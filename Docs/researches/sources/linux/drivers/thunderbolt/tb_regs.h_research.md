# Research: sources/linux/drivers/thunderbolt/tb_regs.h

## Purpose

`tb_regs.h` defines the Thunderbolt and USB4 switch, port, adapter, hop, TMU, plug-event, low-power, and link-controller register layouts and bit definitions used by the driver when reading or writing hardware configuration spaces.

This header is the register map companion to the object model in `tb.h`. It names config-space offsets, masks, packed register headers, port types, router operation opcodes, and adapter-specific fields needed for topology discovery, path programming, low-power handling, bandwidth allocation, and USB4 sideband operations.

## Important APIs and Data Structures

- `TB_ROUTE_SHIFT` defines route encoding granularity, and `TB_MAX_CONFIG_RW_LENGTH` caps config-space transfer length.
- Capability enums identify switch capabilities, vendor-specific switch capabilities, and port capabilities.
- `enum tb_port_state` represents PHY state values such as disabled, connecting, up, CL states, and unplugged.
- Capability structures include `tb_cap_basic`, short and long extended capability headers, `tb_cap_any`, `tb_cap_link_controller`, `tb_cap_phy`, `tb_eeprom_ctl`, and `tb_cap_plug_events`.
- `struct tb_regs_switch_header` is the switch/router header at switch config-space address zero. It carries vendor/device IDs, first capability offset, upstream port, max port, depth, route, enabled bit, plug-event delay, CMUV, and Thunderbolt/USB4 version.
- Router register constants (`ROUTER_CS_*`) include sleep/wake/control/status bits and the router-operation command/status register.
- `enum usb4_switch_op` lists USB4 router operations for DP resource query/allocation, NVM access, DROM read, sector size, and buffer allocation.
- `enum tb_port_type` and `struct tb_regs_port_header` define adapter type and per-port config-space header fields, including HopID limits and NFC credits.
- Adapter register groups define basic adapter, TMU adapter, lane adapter, USB4 port, DisplayPort, PCIe, and USB3 fields.
- `struct tb_regs_hop` describes the two-dword hop table entry used to route packets through a switch.
- Later constants cover Thunderbolt 3 TMU VSEC registers, Titan Ridge-specific TMU bits, plug event control, CP low-power registers, and link-controller registers.

## Control Flow

Topology discovery starts by reading `struct tb_regs_switch_header` and `struct tb_regs_port_header` through config-space helpers declared in `tb.h`. The switch header supplies route and depth; the port header supplies adapter type and HopID limits. `tb.c` then uses those cached fields through `struct tb_switch.config` and `struct tb_port.config` to decide which ports can be scanned, tunneled, or exposed as resources.

Capability walking uses basic and extended capability headers to find PHY, adapter, USB4, plug-event, TMU, low-power, and link-controller capabilities. Offsets found during that process are cached in `struct tb_switch` or `struct tb_port` fields declared in `tb.h`.

Path creation programs `struct tb_regs_hop` entries in `TB_CFG_HOPS`. Each hop chooses an outgoing port, next HopID, initial credits, flow-control bits, shared-buffer bits, priority, weight, optional counters, and enable/pending state. Tunnel code uses those entries to build PCIe, USB3, DP, and DMA paths.

Link configuration uses lane adapter registers. Width and speed support come from `LANE_ADP_CS_0`; requested/current speed and width, CLx enable bits, lane disable, and bonding bits are in `LANE_ADP_CS_1`. `tb.c` depends on helper functions backed by these fields when it configures dual-lane and asymmetric Gen 4 links.

DisplayPort bandwidth control uses DP adapter registers. `ADP_DP_CS_2` holds negotiated rate/lane fields, group ID, CM ID, granularity, and estimated bandwidth. `ADP_DP_CS_8` holds requested bandwidth and request/enable bits for bandwidth allocation mode. `tb.c` uses USB4 DP helper APIs that map to these definitions.

USB3 bandwidth control uses USB3 adapter register masks for consumed and allocated upstream/downstream bandwidth, scale, host-controller allocation, and maximum supported link rate. PCIe and DP enable bits are similarly abstracted through helper APIs.

## Dependencies

- Includes `<linux/types.h>` and relies on kernel bit macros such as `BIT()` and `GENMASK()` in the including environment.
- Supplies data types used by `tb.h`, especially `struct tb_regs_switch_header`, `struct tb_regs_port_header`, `struct tb_regs_hop`, `enum tb_port_type`, and USB4 version/register masks.
- Consumed by switch, port, path, USB4, link-controller, TMU, retimer, NVM, and native connection-manager implementation files.

## Integration Points

- `tb.h` embeds switch and port register headers directly in `struct tb_switch` and `struct tb_port`.
- `tb.c` uses port type values, route/depth fields, link width helpers backed by lane registers, DP bandwidth helpers backed by DP register masks, and USB4 version checks.
- USB4 router operation helpers use `enum usb4_switch_op` and `ROUTER_CS_26_*` status/opcode fields.
- Link-controller and low-power code use `TB_LC_*`, `TB_LOW_PWR_*`, and CLx-related lane/TMU bits.
- Path code uses `struct tb_regs_hop` and adapter credit constants to program tunnels.
- Plug-event setup and PCIe command tunneling use `TB_PLUG_EVENTS_*` offsets and masks.

## Risks

- Packed bitfield structures must match hardware layout. Any compiler, endian, or field-width mismatch would affect config-space interpretation.
- Some constants are generation-specific or adapter-specific. Using Titan Ridge-only TMU bits or DP-only bandwidth fields on unsupported hardware can produce invalid writes.
- The file contains aliases/redefinitions for `ADP_DP_CS_8` and related DP bits in comments for DP bandwidth mode; consumers must treat them consistently.
- Route, port, and HopID limits are hardware-facing. Failing to respect `TB_MAX_CONFIG_RW_LENGTH`, max port numbers, or max HopIDs can corrupt unrelated config entries.
- Link width fields distinguish target, current, symmetric, and asymmetric encodings. Confusing adapter perspective with router perspective can invert upstream/downstream bandwidth behavior.

## Test/Build Signals

- Compile with warnings enabled across Thunderbolt/USB4 code to catch bad masks, enum mismatches, and packed-structure access problems.
- Hardware or emulation tests should read switch/port headers, walk capabilities, verify route/depth interpretation, and program/deprogram hop entries.
- Link tests should cover single-lane, dual-lane bonding, CL0s/CL1/CL2 enablement, Gen 4 asymmetric TX/RX transitions, and restoration to symmetric width.
- DP tests should cover HPD, DP IN/OUT enablement, bandwidth mode, group IDs, estimated bandwidth, requested bandwidth, and allocated bandwidth.
- USB3 and PCIe tests should validate adapter enable bits, bandwidth accounting registers, xHCI connection state, and wake/sleep bits.
