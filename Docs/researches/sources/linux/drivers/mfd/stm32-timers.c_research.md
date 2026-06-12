# Research: sources/linux/drivers/mfd/stm32-timers.c

## Purpose

This file is the STM32 general-purpose timer MFD parent driver. It maps timer registers, provides shared DMA burst-read support, discovers counter width and IRQ resources, manages DMA channels, and populates timer child devices.

## Important APIs/Data Structures

- `stm32_timers_dma_burst_read()` is an exported helper for child drivers that need DMA reads from timer registers.
- `stm32_timers_regmap_cfg` defines the 32-bit MMIO regmap.
- `stm32_timers_probe_hwcfgr()` validates optional IP ID and derives `max_arr`.
- `stm32_timers_dma_probe()` and `_remove()` request and release optional DMA channels.
- `stm32_timers_irq_probe()` records either one global IRQ or four dedicated IRQs.
- `stm32_timers_probe()` and `_remove()` manage parent lifetime.

## Control Flow

Probe allocates state, maps the MMIO resource, stores the physical base for DMA, creates a clocked regmap using the `"int"` clock, obtains the timer clock, discovers hardware configuration, records IRQs, requests optional DMA channels, stores driver data, and populates child DT nodes. Remove depopulates children before releasing DMA channels to avoid races.

DMA burst read validates arguments and channel availability, serializes with a mutex, DMA maps the destination buffer, configures the selected DMA channel to read from `TIM_DMAR`, programs DMA burst registers, enables the matching DMA request bit, waits for completion or timeout, then disables the request, clears timer state, terminates DMA, unmaps, and unlocks.

## Dependencies

The file depends on DMAengine, completions, mutexes, regmap MMIO with clock handling, platform IRQ APIs, OF population, reset/clock headers, and STM32 timer register definitions from `<linux/mfd/stm32-timers.h>`.

## Integration Points

Child drivers use `dev_get_drvdata()` on the parent device to access `struct stm32_timers`, including regmap, clock, IRQs, `max_arr`, and DMA facilities. The driver binds to `"st,stm32-timers"` and `"st,stm32mp25-timers"`.

## Risks

DMA burst operations manipulate shared timer registers and serialize only the DMA helper, so child drivers must coordinate timer configuration. DMA channel errors other than missing channels fail probe after releasing any acquired channels. Dedicated IRQ configuration requires all four named IRQs if any dedicated IRQs are present. The hardware config path rejects unexpected IP ID values.

## Test/Build Signals

Build signals include successful export of `stm32_timers_dma_burst_read()` and compilation with DMAengine. Runtime tests should cover legacy ARR width probing, STM32MP25 IPID validation, global and dedicated IRQ DT layouts, optional DMA absence, successful DMA burst completion, timeout cleanup, and child depopulation before DMA release.
