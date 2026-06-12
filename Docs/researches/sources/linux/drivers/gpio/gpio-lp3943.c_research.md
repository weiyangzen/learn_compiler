# Research: sources/linux/drivers/gpio/gpio-lp3943.c

## Purpose
This driver exposes the 16 GPIO-capable pins of the TI/National LP3943 MFD device. It coordinates with the LP3943 parent to reserve pins and program per-pin mux modes for input or output.

## Important APIs/Data Structures
`enum lp3943_gpios` names GPIO1 through GPIO16. `struct lp3943_gpio` stores the gpiochip, parent `struct lp3943`, and an `input_mask` tracking software direction. Core callbacks include request/free, direction input/output, get, set, and helper functions for input and output status.

## Control Flow
Probe gets the parent LP3943 data, copies a gpiochip template, sets the parent pointer, and registers it. Request uses `test_and_set_bit` on the parent `pin_used` bitmap. Direction input programs the mux to `LP3943_GPIO_IN` and marks the input bit; direction output sets the value mode first and clears the input bit. Get chooses input-status or output-status register paths based on `input_mask`.

## Dependencies
It depends on `linux/mfd/lp3943.h`, LP3943 parent read/update helpers, platform probing, and gpiolib.

## Integration Points
The OF compatible is `ti,lp3943-gpio`, and the platform driver name is `lp3943-gpio`. It shares pin allocation with other LP3943 functions through the parent `pin_used` bitmap and mux configuration table.

## Risks
The chip lacks a direction register, so `input_mask` is software state and can become stale if another function changes mux state outside this driver. `test_and_set_bit` uses the parent bitmap as shared ownership; missing free paths from consumers would keep pins busy.

## Test/Build Signals
Build signals include parent MFD API availability. Runtime tests should cover pin reservation conflicts, input/output mode programming, reads from both GPIO_A/B input registers, output status decoding, and error propagation from LP3943 I2C helpers.
