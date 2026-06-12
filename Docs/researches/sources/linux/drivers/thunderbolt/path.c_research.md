# Research: sources/linux/drivers/thunderbolt/path.c

## Purpose

`path.c` manages Thunderbolt path discovery, allocation, activation, deactivation, and cleanup. A path is a sequence of hop entries through one or more switches that maps an ingress port and HopID to an egress port and next HopID, enabling protocol tunnels and control/data routing across the topology.

## Important APIs and Data Structures

- Discovery/allocation: `tb_path_discover()` and `tb_path_alloc()`.
- Lifecycle: `tb_path_activate()`, `tb_path_deactivate()`, and `tb_path_free()`.
- Per-hop cleanup: `tb_path_deactivate_hop()`.
- Validation/search helpers: `tb_path_is_invalid()` and `tb_path_port_on_path()`.
- Core structures are `struct tb_path`, `struct tb_path_hop`, and hardware `struct tb_regs_hop`.

## Control Flow

`tb_path_discover()` follows existing hardware hop entries starting from a source port and HopID. If the source HopID is unknown but a destination is known, it scans possible source HopIDs for one that reaches the requested destination. It reads hop entries until an inactive hop or maximum hop count, then allocates a `struct tb_path`, optionally reserves discovered HopIDs, and records each in/out port and next HopID.

`tb_path_alloc()` builds a new path between source and destination by walking the topology with `tb_next_port_on_path()`. It reserves input and output HopIDs on each hop, handles dual-link and bonded-link selection, and sets the final output HopID to the requested destination HopID. On any allocation failure it frees already reserved IDs.

`tb_path_activate()` activates from the last hop backwards. It clears counters, adds non-flow-controlled credits, deactivates any stale hop entry, fills a `tb_regs_hop` with next hop, output port, credits, PM, priority, flow-control flags, shared buffer flags, counter settings, and enable bit, then writes it to path config space. Failure deactivates partially written hops and deallocates credits. `tb_path_deactivate()` disables hop entries, waits for pending traffic to drain, clears flow-control fields when appropriate, deallocates NFC credits, and marks the path inactive.

## Dependencies

- `tb.h` for path, port, switch, topology-walk, config-space, logging, and constants.
- Linux slab, errno, delay, and ktime helpers.
- Switch/port helpers from `switch.c`, especially HopID alloc/release, NFC credit updates, counter clearing, and topology traversal.

## Integration Points

- Tunnel implementations use this file to create and activate protocol paths for PCIe, DisplayPort, USB3, DMA, and control flows.
- `switch.c` calls `tb_path_deactivate_hop()` while resetting host routers and clearing protocol adapter path config spaces.
- Path activation depends on current port topology, dual-link metadata, and link bonding state maintained by switch code.
- HopID allocation is coordinated through per-port IDAs initialized and destroyed by switch allocation/release.

## Risks

- Path activation order matters: writing earlier hops before later hops could route traffic into an incomplete path.
- Deactivation waits up to 500 ms per hop for pending traffic; timeouts can leave stale hardware state.
- Flow-control clearing differs for USB4 and pre-USB4 adapters because some fields are vendor-defined.
- Dual-link path selection must match bonded/non-bonded link state, or tunnels may be programmed onto the wrong lane.
- `tb_path_free()` releases HopIDs only when `alloc_hopid` is set; callers must set ownership correctly.

## Test and Build Signals

- Build validates exported path helpers and `tb_regs_hop` field usage.
- Runtime tunnel setup should show path activation debug output and no failed hop writes.
- Hot-unplug tests should verify `tb_path_is_invalid()` detects unplugged switches.
- Reset and teardown tests should verify path deactivation drains or reports timeouts without leaking HopIDs or NFC credits.
