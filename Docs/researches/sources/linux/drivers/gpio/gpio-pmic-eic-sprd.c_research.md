# Research: sources/linux/drivers/gpio/gpio-pmic-eic-sprd.c

## Purpose
This driver exposes Spreadtrum PMIC EIC lines as a 16-line input-only gpiochip with debounce support and nested IRQ handling through the parent PMIC regmap.

## Important APIs/Data Structures
`struct sprd_pmic_eic` holds the gpiochip, parent regmap, register offset, cached IRQ registers, buslock mutex, and parent IRQ. Register constants define data, data mask, interrupt event, enable, status, clear, trigger, and debounce-control offsets.

## Control Flow
Probe gets the platform IRQ, parent regmap, `reg` offset, requests a threaded IRQ, initializes input GPIO callbacks and irqchip settings, and registers the gpiochip. Request/free updates the data mask bit. IRQ mask/unmask and type callbacks update cached values, then `irq_bus_sync_unlock()` writes event polarity, enable, and trigger pulse. The threaded handler reads masked status, clears each interrupt, dispatches nested IRQs, and toggles polarity to emulate edge triggers on level-only hardware.

## Dependencies
The driver depends on a parent PMIC regmap, OF platform data, GPIO core, threaded IRQ support, and pinconf input debounce config.

## Integration Points
It matches `sprd,sc2731-eic` and uses the parent device's regmap rather than mapping its own resource. Debounce is exposed as `PIN_CONFIG_INPUT_DEBOUNCE` and programmed per line in millisecond units.

## Risks
The hardware only supports level triggering, so edge emulation depends on reading stable line state and flipping event polarity; noisy signals can cause retry warnings or missed edges. Cached IRQ registers are per-controller and synchronized under `buslock`; bypassing that pattern would desynchronize hardware. `IRQF_NO_SUSPEND` means interrupts can run during suspend-sensitive phases.

## Test/Build Signals
Build requires regmap, OF, GPIO, and IRQ support. Runtime validation should include input reads, request/free mask behavior, debounce programming, level IRQs, emulated rising/falling/both edge IRQs, and parent regmap offset correctness.
