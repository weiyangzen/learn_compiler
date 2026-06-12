# Research: sources/linux/drivers/net/ethernet/sunplus/spl2sw_int.h

## Purpose
This header exposes the Sunplus interrupt and NAPI callback functions to probe and netdev setup code.

## Important APIs/Data Structures
It declares `spl2sw_rx_poll()`, `spl2sw_tx_poll()`, and `spl2sw_ethernet_interrupt()`. The prototypes use Linux `struct napi_struct` and `irqreturn_t`.

## Control Flow
No executable control flow is present. The declarations define the entry points registered with the kernel NAPI and IRQ frameworks.

## Dependencies
Consumers need kernel interrupt and NAPI type definitions available through included Linux headers. The implementation depends on Sunplus shared state passed as IRQ `dev_id` or recovered through `container_of()`.

## Integration Points
`spl2sw_driver.c` passes `spl2sw_ethernet_interrupt()` to `devm_request_irq()` and registers `spl2sw_rx_poll()`/`spl2sw_tx_poll()` with `netif_napi_add()` and `netif_napi_add_tx()`.

## Risks
The header does not document that the IRQ `dev_id` must be `struct spl2sw_common *`, so misuse would fail at runtime rather than compile time.

## Test/Build Signals
Compile coverage catches signature drift. Runtime validation comes from IRQ request success and NAPI activity under traffic.
