# Research: sources/linux/drivers/net/ethernet/sfc/efx_common.h

## Purpose
Declares shared SFC driver APIs for I/O setup, common structure lifecycle, queue sizing, link flow-control state, datapath start/stop, stats, reset, monitoring, MCDI logging, MAC/netdev feature operations, port identity, and representor attach/detach.

## Important APIs/Data Structures
- Queue size constants: `EFX_MAX_DMAQ_SIZE`, `EFX_DEFAULT_DMAQ_SIZE`, `EFX_MIN_DMAQ_SIZE`, `EFX_MAX_EVQ_SIZE`, and `EFX_MIN_EVQ_SIZE`.
- Lifecycle declarations: `efx_init_io()`, `efx_fini_io()`, `efx_init_struct()`, and `efx_fini_struct()`.
- Reset declarations and `EFX_ASSERT_RESET_SERIALISED()` capture reset ordering expectations.
- Inline `efx_check_disabled()`, `efx_schedule_channel()`, and `efx_schedule_channel_irq()` provide small common helpers.
- Netdev operation helpers include MAC address, RX mode, features, MTU, timestamp/offload checks, and physical port names.

## Control Flow
Inline helpers check disabled state, schedule NAPI locally, or schedule NAPI from IRQ. Other runtime behavior is implemented in `efx_common.c`.

## Dependencies
- Uses `struct efx_nic`, `struct efx_channel`, `struct net_device`, `enum reset_type`, and netdev feature types from local/common headers.
- Optional MCDI logging declarations switch to no-op inlines when logging is disabled.

## Integration Points
- Included by `efx.h`, `efx.c`, `efx_channels.c`, and ethtool-related code.
- Provides the shared API boundary between netdev/PCI lifecycle and hardware-specific NIC type callbacks.

## Risks
- Queue size constants affect allocation, ethtool validation, and event queue sizing.
- `EFX_ASSERT_RESET_SERIALISED()` is a debug contract only; production correctness still depends on callers holding RTNL or the documented lock.
- No-op MCDI logging inlines mean code must not depend on logging side effects.

## Test/Build Signals
- Build success verifies declarations against common implementation and optional config branches.
- Open/stop/reset, ethtool ring changes, MTU changes, and feature toggles exercise most declared APIs.
