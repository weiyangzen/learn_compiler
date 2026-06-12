# Research: sources/linux/drivers/net/ethernet/sfc/tc_bindings.c

## Purpose
This file connects the Solarflare/Xilinx `sfc` driver to Linux traffic-control block and flower offload callbacks. It creates per-block binding objects, routes flower operations into the TC offload implementation, and reacts to netdevice unregister events that can invalidate tunnel egress devices.

## Important APIs/Data Structures
`struct efx_tc_block_binding` records the owning `efx_nic`, optional representor `efx_rep`, bound `net_device`, and `flow_block`. Public entry points are `efx_tc_setup_block()`, `efx_tc_setup()`, `efx_tc_indr_setup_cb()`, `efx_tc_block_unbind()`, and `efx_tc_netdev_event()`. The callback `efx_tc_block_cb()` accepts only `TC_SETUP_CLSFLOWER` and delegates to `efx_tc_flower()`.

## Control Flow
Direct setup comes through `.ndo_setup_tc` via `efx_tc_setup()`, which rejects VFs and missing TC state, then handles `TC_SETUP_CLSFLOWER` or `TC_SETUP_BLOCK`. Block bind allocates an `efx_tc_block_binding`, allocates a `flow_block_cb`, and registers it with `flow_block_cb_add()`. Unbind looks up the matching binding and removes the callback. Indirect setup follows a similar bind/unbind path through `flow_indr_block_cb_alloc()` and `flow_indr_block_cb_remove()`, with binder and OVS-port filtering before registration.

## Dependencies
The file depends on `tc_bindings.h`, `tc.h`, and `tc_encap_actions.h`, plus kernel TC block APIs. It assumes `efx->tc->block_list` is initialized and uses `ASSERT_RTNL()` for binding lookup.

## Integration Points
The main integration point is Linux TC flower offload: block callbacks invoke `efx_tc_flower()` with the bound netdevice and optional representor. Netdevice unregister notifications call `efx_tc_unregister_egdev()` so tunnel encapsulation state can drop references to disappearing devices.

## Risks
Lifetime handling is centered on the flow block cleanup callback; missing or duplicate unbinds can leave stale bindings, though teardown tolerates already-unbound blocks when `efx->tc->up` is false. Indirect bind filtering currently rejects OVS internal ports after detecting them, so changing OVS support requires careful binder semantics.

## Test/Build Signals
This file is compiled only when SR-IOV TC support is enabled through the header gating. Build signals include successful resolution of `flow_block_cb_*`, `flow_indr_block_cb_*`, and `efx_tc_flower()`. Runtime signals are debug messages for direct, semi-direct, and indirect block bind/unbind, plus warnings on unexpected unbinds.
