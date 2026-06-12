# Research: sources/linux/drivers/media/rc/gpio-ir-tx.c

## Purpose
This file implements a GPIO bit-banged IR transmitter. It registers a raw IR TX rc-core device and toggles a GPIO according to requested pulse/space durations, optionally modulated by carrier frequency and duty cycle.

## Important APIs/Data Structures
`struct gpio_ir` stores the GPIO descriptor, carrier, and duty cycle. rc callbacks are `gpio_ir_tx`, `gpio_ir_tx_set_carrier`, and `gpio_ir_tx_set_duty_cycle`. Helper paths implement unmodulated and carrier-modulated transmission with busy delays.

## Control Flow
Probe allocates state, allocates an `RC_DRIVER_IR_RAW_TX` device, obtains an output GPIO, sets default carrier 38 kHz and 50 percent duty, assigns TX callbacks, and registers with rc-core. During transmit, local interrupts are disabled, then the driver either toggles the GPIO once per pulse/space segment or rapidly toggles carrier pulses during pulse segments until each requested edge time is reached.

## Dependencies
It depends on platform device/OF, gpiod, high-resolution kernel time helpers, delay APIs, and rc-core raw TX support. Kconfig excludes PREEMPT_RT because this implementation disables local IRQs and busy-waits.

## Integration Points
The OF compatible string is `gpio-ir-tx`. Userspace transmits through the rc-core/LIRC raw TX interface, which invokes the `tx_ir` callback and optional carrier/duty setters.

## Risks
Transmission timing is CPU-bound and blocks local interrupts, so long buffers affect system latency. Carrier validation only rejects values above 500 kHz; very low nonzero carrier values may produce impractical pulse/space calculations. GPIO polarity is assumed active-high.

## Test/Build Signals
Build under `CONFIG_IR_GPIO_TX`. Runtime validation should verify OF probe, carrier/duty setters, modulated 38 kHz output on a scope or receiver, unmodulated mode when carrier is zero, and correct return count from transmit.
