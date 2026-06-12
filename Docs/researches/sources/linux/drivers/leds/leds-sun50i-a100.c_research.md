# Research: sources/linux/drivers/leds/leds-sun50i-a100.c

## Purpose
This platform driver controls the Allwinner A100 LEDC, a memory-mapped RGB serial LED controller. It registers DT child RGB LEDs as multicolor LED class devices and transfers pixel data through FIFO PIO or DMA.

## Important APIs/Data Structures
`struct sun50i_a100_ledc` owns MMIO base, clocks, reset, DMA resources, pixel buffer, transfer state, format/timing configuration, and a flexible array of LEDs. `struct sun50i_a100_ledc_led` stores a multicolor class device, RGB subleds, and LED address. Important APIs include `led_classdev_multicolor_register_ext()`, DMAengine slave transfers, `iowrite32_rep()`, `devm_request_irq()`, clocks, reset controls, and PM ops.

## Control Flow
Probe pre-validates child `reg` and `color`, allocates private state sized by LED count, parses pixel format/timing properties, maps registers, obtains clocks/reset, prepares DMA or a normal buffer, requests IRQ, resumes hardware, and registers each RGB LED. Brightness updates compute RGB components, write one pixel in the buffer, and either start a transfer or queue/extend the next transfer. IRQ handling completes transfers, starts queued transfers, or feeds more FIFO data for PIO. Suspend waits for active transfer completion, then disables clocks and asserts reset.

## Dependencies
The driver depends on MMIO, platform resources, DMAengine, clocks, reset controls, IRQs, LED multicolor class, firmware node properties, and PM support. It matches `allwinner,sun50i-a100-ledc`.

## Integration Points
Each child node maps a logical multicolor LED to a controller address. Parent device properties tune serial LED timing and channel ordering. The LED class writes into the shared pixel buffer; hardware transfer is asynchronous and interrupt-driven.

## Risks
The driver allocates a full `LEDC_MAX_LEDS` buffer even if only a few LEDs are present. Transfer queuing only keeps the maximum next length, so repeated updates coalesce but do not preserve intermediate states. Suspend waits in a polling loop and can stall if hardware never reports transfer finish. DMA setup falls back to PIO only for DMA prep errors after a channel exists, but non-`-ENODEV` DMA request errors fail probe. Timing calculation returns silently if module clock rate is zero.

## Test/Build Signals
Build requires DMAengine, LED multicolor, clk, reset, and platform MMIO support. Runtime checks should verify PIO and DMA paths, IRQ transfer completion, queued brightness updates, DT validation for `reg`/RGB color, suspend/resume with active transfers, and pixel format ordering.
