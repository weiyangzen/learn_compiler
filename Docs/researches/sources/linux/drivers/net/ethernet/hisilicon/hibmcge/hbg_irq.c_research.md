# Research: sources/linux/drivers/net/ethernet/hisilicon/hibmcge/hbg_irq.c

## Purpose
Initializes HIBMCGE MSI/MSI-X vectors, defines interrupt metadata, dispatches interrupt status bits to handlers, schedules TX/RX NAPI, records IRQ counts, and schedules resets for severe errors.

## Important APIs/Data Structures
Exports `hbg_irq_init`. Uses `struct hbg_irq_info`, `struct hbg_vector`, static `hbg_irqs[]`, and handler functions for TX, RX, RX buffer availability, and error interrupts.

## Control Flow
Initialization allocates exactly four PCI IRQ vectors, requests the first three (`tx`, `rx`, `err`), allocates stats counters, and installs the IRQ table in `priv->vectors`. The top-level handler reads combined interrupt status, skips disabled masks, disables and clears the active interrupt, increments its counter, invokes the metadata handler, and re-enables only entries marked `re_enable`.

## Dependencies
Depends on PCI IRQ allocation, devm IRQ requests, `hbg_hw` IRQ status/mask/clear helpers, NAPI scheduling, and reset task scheduling from common/main code.

## Integration Points
Called during device init before netdev registration. TX/RX interrupts feed the NAPI pollers in `hbg_txrx.c`; error interrupts feed `hbg_err_reset_task_schedule`; counters are exposed through debugfs and diagnose push.

## Risks
The driver requires exactly `HBG_VECTOR_NUM` vectors but does not request the MDIO vector. Incorrect mask handling can leave interrupts disabled or cause storms. Error interrupt reset policy is encoded in table metadata and must match hardware severity.

## Test/Build Signals
Signals include successful vector allocation/request, rising IRQ counters, TX/RX NAPI execution, and reset scheduling on severe injected error interrupts.
