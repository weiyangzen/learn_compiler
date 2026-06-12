# Research: sources/linux/drivers/net/ethernet/wangxun/libwx/wx_lib.h

## Purpose

This header declares the shared libwx data-path, interrupt, resource, feature, statistics, ring, and service-timer APIs implemented by `wx_lib.c`. It is the interface used by Wangxun drivers and other libwx modules to reuse common queue and packet-processing behavior.

## important APIs/data structures

- Packet/data-path declarations include `wx_decode_ptype`, `wx_alloc_rx_buffers`, `wx_desc_unused`, and `wx_xmit_frame`.
- NAPI and interrupt declarations include `wx_napi_enable_all`, `wx_napi_disable_all`, `wx_reset_interrupt_capability`, `wx_clear_interrupt_scheme`, `wx_init_interrupt_scheme`, `wx_msix_clean_rings`, `wx_free_irq`, `wx_write_eitr`, and `wx_configure_vectors`.
- Resource declarations include ISB setup/free/read helpers, all-ring clean helpers, `wx_free_resources`, and `wx_setup_resources`.
- Netdev integration declarations include `wx_get_stats64`, `wx_set_features`, `wx_fix_features`, and `wx_features_check`.
- Runtime reconfiguration and service declarations include `wx_set_ring`, `wx_service_event_schedule`, `wx_service_event_complete`, and `wx_service_timer`.

## control flow

- The header has no executable control flow. It defines the call surface for driver lifecycle paths: interrupt scheme setup, resource allocation, NAPI enablement, TX/RX operation, feature updates, and cleanup.
- Open paths generally initialize interrupts and resources before enabling NAPI; close paths disable NAPI, free IRQs/resources, and clear interrupt capability.

## Dependencies

- Requires consumers to have kernel networking types visible, including `struct wx`, `struct wx_ring`, `struct sk_buff`, `struct net_device`, `struct rtnl_link_stats64`, `netdev_tx_t`, `netdev_features_t`, and `irqreturn_t`.
- Depends conceptually on structure and register definitions from `wx_type.h`, although this header keeps includes minimal.

## integration points

- PF/VF netdev operations use this header for transmit, stats, feature, and service timer callbacks.
- `wx_hw.c` calls `wx_alloc_rx_buffers` during RX ring configuration and `wx_write_eitr` from coalescing/hardware interrupt programming.
- `wx_ethtool.c` indirectly depends on ring/resource and ITR behavior declared here through coalescing, ringparam, and stats paths.

## Risks

- Signature drift from `wx_lib.c` or kernel callback prototypes would affect all consumers.
- The header does not document lifecycle ordering, so drivers must pair setup/free and NAPI/IRQ operations correctly.
- Because it exposes broad shared behavior, incompatible semantic changes can break PF and VF drivers at runtime without changing prototypes.

## test/build signals

- Build signal: compiling all Wangxun drivers checks declarations against implementations and callback assignments.
- Runtime signal: successful netdev open, traffic, stats reads, feature toggles, and close validate most declarations.
- Failure signal: unresolved symbols, incompatible function pointer warnings, or lifecycle crashes usually indicate misuse of this shared interface.
