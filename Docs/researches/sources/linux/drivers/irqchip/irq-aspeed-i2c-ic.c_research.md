# Research: sources/linux/drivers/irqchip/irq-aspeed-i2c-ic.c

## Purpose
This file implements the Aspeed I2C interrupt combiner, mapping per-bus I2C interrupt status bits to child Linux IRQs.

## Important APIs/data structures
Driver state is `struct aspeed_i2c_ic`, containing the mapped status base and irqdomain. Important routines include `aspeed_i2c_ic_irq_handler()`, `aspeed_i2c_ic_map_irq_domain()`, and `aspeed_i2c_ic_of_init()`. The controller supports `ASPEED_I2C_IC_NUM_BUS` child lines.

## Control flow
DT init maps the status register, obtains the parent IRQ, creates a linear irqdomain, and installs a chained handler. The chained handler reads pending I2C bus bits and dispatches each set bit through the child domain. Domain mapping assigns simple IRQ chip handling to each bus line.

## Dependencies
The file depends on IRQ domains, chained IRQ helpers, OF address/IRQ parsing, MMIO accessors, and core Linux IRQ APIs.

## Integration points
It registers `IRQCHIP_DECLARE()` entries for `aspeed,ast2400-i2c-ic` and `aspeed,ast2500-i2c-ic`. I2C controller nodes consume the child IRQs exposed by the domain.

## Risks
The fixed bus count must match the SoC variant. The handler only dispatches bits visible in the status register, so incorrect register mapping or parent IRQ configuration will block all I2C bus interrupts.

## Test/build signals
The file is built through Aspeed architecture selection. Runtime signals include irqdomain creation, chained parent IRQ activity, and child I2C controller interrupts firing for each active bus.
