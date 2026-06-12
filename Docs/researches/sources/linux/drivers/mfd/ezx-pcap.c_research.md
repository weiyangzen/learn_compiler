# Research: sources/linux/drivers/mfd/ezx-pcap.c

## Purpose
This file implements the Motorola EZX PCAP2 SPI MFD driver. It provides low-level 32-bit SPI register access, a cascaded IRQ controller, asynchronous ADC queueing, touchscreen ADC bit control, and platform-data-driven child device registration.

## Important APIs/Data Structures
- `struct pcap_chip` stores SPI state, IO lock, IRQ base/mask state, workqueue, and ADC queue state.
- Exported register APIs: `ezx_pcap_write()`, `ezx_pcap_read()`, and `ezx_pcap_set_bits()`.
- Exported IRQ helpers: `irq_to_pcap()` and `pcap_to_irq()`.
- Exported ADC helpers: `pcap_set_ts_bits()` and `pcap_adc_async()`.
- `pcap_irq_chip` models the cascaded PCAP interrupt controller.

## Control Flow
Probe requires platform data, configures 32-bit SPI mode, sets up an ordered workqueue, configures interrupt routing, installs Linux IRQ descriptors for the PCAP IRQ range, masks/acks all PCAP interrupts, and installs a chained handler on the parent GPIO/SPI IRQ. It requests the ADC-done IRQ and registers platform child devices from `pdata->subdevs`. Parent IRQ handling queues work that reads ISR/MSR, acknowledges events, and dispatches unmasked child IRQs. ADC requests are queued, triggered one at a time, completed by ADC IRQ, and callbacks receive two samples.

## Dependencies
- SPI core, platform data from `linux/mfd/ezx-pcap.h`, GPIO legacy API, IRQ core, workqueues, spinlocks, and platform devices.

## Integration Points
- Board files provide `pcap_platform_data`, IRQ base, GPIO, subdevices, and optional init hook.
- Child drivers use exported PCAP register, IRQ, and ADC helpers.
- The driver is registered by `subsys_initcall()` for early availability.

## Risks
- This is legacy platform-data code; missing or incorrect pdata fails probe or misroutes IRQs.
- ADC requests allocate memory and rely on callback completion; queue overflow returns `-EBUSY`.
- IRQ handling is deferred to a workqueue and loops while the GPIO remains asserted, so broken hardware signaling can keep work active.

## Test/Build Signals
- Build signal is SPI modalias `ezx-pcap` and exported PCAP symbols.
- Runtime validation should cover child registration, cascaded IRQ delivery, ADC callback ordering, and remove cleanup.
- SPI register read/write traces are useful for diagnosing bus format issues.
