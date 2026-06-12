# Research: sources/linux/drivers/platform/cznic/turris-omnia-mcu-gpio.c

## Purpose
This file implements the Turris Omnia MCU GPIO controller and nested IRQ controller. It maps MCU status/control bits to Linux GPIO lines, handles old and new MCU interrupt APIs, exposes front-button mode sysfs control, and provides an IRQ request helper for other MCU feature drivers.

## Important APIs/Data Structures
`omnia_gpios[64]` describes each GPIO or interrupt-only line: read command, control command, status bit, control bit, interrupt bit, and required firmware features. `omnia_int_to_gpio_idx[32]` maps MCU interrupt bits to GPIO offsets. The driver fills `mcu->gc` as a `struct gpio_chip` and uses IRQ state fields in `struct omnia_mcu`: `mask`, `rising`, `falling`, `both`, `cached`, `is_cached`, `last_status`, and button emulation state.

Public functions are `omnia_mcu_register_gpiochip` and `omnia_mcu_request_irq`.

## Control Flow
Registration initializes the mutex, configures GPIO callbacks, valid masks, OF xlate mapping, nested IRQ chip, and adds the gpiochip. If firmware lacks the new interrupt API, it reads and caches the status word and sets up delayed work for front-button release emulation. It then requests the MCU parent IRQ as a threaded handler.

GPIO get/set paths translate offsets into MCU status or control commands. Multi-get groups reads by command type; multi-set batches general and extended control writes. IRQ mask/type state is accumulated in memory and, for new firmware, synchronized to the MCU with interleaved rising/falling masks during `irq_bus_sync_unlock`. Interrupt handling reads pending interrupts with `OMNIA_CMD_GET_INT_AND_CLEAR` on new firmware or computes edges by comparing status words on old firmware, then dispatches nested IRQs.

## Dependencies
The file depends on gpiolib, gpiolib IRQ chip support, OF GPIO spec translation, I2C MCU command helpers, threaded IRQs, sysfs, workqueues, bitfield helpers, and optional feature users that request interrupt bits.

## Integration Points
The base MCU driver calls `omnia_mcu_register_gpiochip`. Device tree consumers can reference GPIOs with three-cell specs mapping bank and offset. TRNG and keyctl call `omnia_mcu_request_irq` to receive `OMNIA_INT_TRNG` and `OMNIA_INT_MESSAGE_SIGNED` through nested GPIO IRQs.

## Risks
Old firmware lacks precise interrupt cause reporting, so edges are inferred from status changes and button release is emulated after 50 ms. New firmware caches both-edge GPIO values in the interrupt handler; cache invalidation must track mask changes correctly. Some array entries are interrupt-only, not real GPIOs. Front-button mode store calls the locked control helper without taking the mutex locally, so it relies on callers not racing or on helper semantics remaining safe.

## Test/Build Signals
Build with `CONFIG_TURRIS_OMNIA_MCU_GPIO`. Test GPIO valid masks across feature bitmaps, get/set and multi-get/set for each command class, OF xlate banks 0-2, old-firmware edge inference, new-firmware pending interrupt reading, both-edge cache behavior, front-button mode sysfs, nested IRQ dispatch, and TRNG/keyctl IRQ request helpers.
