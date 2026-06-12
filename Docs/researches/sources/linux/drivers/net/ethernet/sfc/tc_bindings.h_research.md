# Research: sources/linux/drivers/net/ethernet/sfc/tc_bindings.h

## Purpose
This header declares the Solarflare TC binding interface used by netdevice setup paths and notifier handlers. It hides the implementation behind `CONFIG_SFC_SRIOV` so non-SRIOV builds can compile without TC binding support.

## Important APIs/Data Structures
When `CONFIG_SFC_SRIOV` is enabled, it forward-declares `struct efx_rep` and exposes `efx_tc_block_unbind()`, `efx_tc_setup_block()`, `efx_tc_setup()`, `efx_tc_indr_setup_cb()`, and `efx_tc_netdev_event()`. The APIs use kernel TC types such as `flow_block_offload`, `tc_setup_type`, `Qdisc`, and `flow_block_cb`.

## Control Flow
The header does not implement control flow beyond the non-SRIOV fallback. Enabled builds route `.ndo_setup_tc`, direct flow-block setup, indirect flow-block setup, and netdevice notifier events into `tc_bindings.c`. Disabled builds provide an inline `efx_tc_netdev_event()` that returns `NOTIFY_DONE`.

## Dependencies
It depends on `net_driver.h` for `struct efx_nic` and related driver definitions, and on `<net/sch_generic.h>` for TC/Qdisc structures when SR-IOV is enabled.

## Integration Points
The declarations are consumed by the main SFC driver code that wires netdevice TC setup and notifier callbacks. The header also integrates with representor support through the optional `struct efx_rep *` argument to `efx_tc_setup_block()`.

## Risks
The conditional declarations mean callers must not reference most TC binding APIs in non-SRIOV builds unless they are similarly gated. Only the notifier helper has a non-SRIOV stub.

## Test/Build Signals
Build coverage should include both `CONFIG_SFC_SRIOV=y/m` and disabled configurations. In disabled builds, only `efx_tc_netdev_event()` is available from this header, and expected behavior is a no-op notifier result.
