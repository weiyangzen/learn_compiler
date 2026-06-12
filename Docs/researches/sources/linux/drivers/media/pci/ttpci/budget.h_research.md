# Research: sources/linux/drivers/media/pci/ttpci/budget.h

## Purpose
`budget.h` defines the shared contract for SAA7146-based budget DVB drivers. It provides the common state structure, card-type constants, debug macro, TS packet size, helper macro for PCI extension data, and prototypes exported by `budget-core.c`.

## Important APIs/data structures
`struct budget_info` describes a card name and type. `struct budget` aggregates the DVB adapter, demux, dmxdev, DVB net device, frontend pointer, I2C adapter, SAA7146 device, DMA buffer/page table, work items, feed and DEBI locks, frontend lock state, and private driver data. Card constants such as `BUDGET_TT`, `BUDGET_FS_ACTIVY`, and DVB-C MK3 variants drive buffer geometry and signal routing in the core. `MAKE_BUDGET_INFO()` binds a local `budget_info` to `struct saa7146_pci_extension_data`.

## Control flow
This header has no runtime control flow, but it shapes the initialization sequence used by card drivers: allocate `struct budget`, fill it through `ttpci_budget_init()`, attach/register a frontend, install hooks, route IRQs through `ttpci_budget_irq10_handler()`, and release through `ttpci_budget_deinit()`.

## Dependencies
The header depends on Linux module, mutex, workqueue, DVB frontend/demux/dmxdev/net headers, and the SAA7146 driver interface. Including it pulls in `saa7146.h`, so users are tied to that PCI bridge abstraction.

## Integration points
All budget-family source files share this header to agree on private state layout and exported helper prototypes. `dev->ext_priv` is expected to point at `struct budget`, and `dvb_frontend->dvb->priv` is expected to resolve back to it for callbacks.

## Risks
Because the state structure is shared across multiple modules, changing fields or lock semantics can break externally compiled budget-family users. The debug macro depends on global `budget_debug` bitmasks. The card-type enum values are ABI-like within the driver family because switch statements in source files assume their meanings.

## Test/build signals
Build validation is primarily compile-time: all budget-family modules should include this header without duplicate macro conflicts, and exported prototypes must match `budget-core.c`. Runtime validation comes indirectly through correct device attach, frontend callbacks, IRQ handling, and DMA feed behavior.
