# Research: sources/linux/drivers/gpio/gpio-pl061.c

## Purpose
This AMBA driver supports ARM PrimeCell PL061 GPIO controllers, exposing one 8-line gpiochip with chained parent IRQ handling and suspend/resume context save.

## Important APIs/Data Structures
`struct pl061` stores raw spinlock, MMIO base, gpiochip, parent IRQ, and saved register context. Register offsets include data alias addresses, `GPIODIR`, interrupt sense/both-edge/event/enable/status/clear registers. `pl061_irq_chip` provides ack, mask/unmask, type, wake, and print callbacks.

## Control Flow
Probe maps the AMBA resource, initializes GPIO callbacks, disables interrupts, sets up a chained gpio IRQ chip using the AMBA IRQ, registers the gpiochip, and stores driver data. Direction output writes the data alias before and after enabling output because PL061 cannot set output data before output mode. The chained IRQ handler reads `GPIOMIS` and dispatches each pending GPIO IRQ.

## Dependencies
The driver depends on AMBA bus enumeration, MMIO resources, GPIO core, chained IRQ support, pinctrl generic request/free helpers, and PM sleep ops.

## Integration Points
It matches AMBA ID `0x00041061`. Wake requests are delegated to the parent IRQ. GPIO request/free use generic pinctrl-aware helpers.

## Risks
IRQ type configuration rejects mixed level and edge modes but otherwise allows no-trigger state and switches to `handle_bad_irq`. Resume replays directions and output values before restoring IRQ registers; attached devices may observe transitions. All register updates are byte accesses and protected with raw spinlocks where read-modify-write is needed.

## Test/Build Signals
Build requires AMBA and GPIO/IRQ support. Runtime tests should cover all direction/value paths, edge/level/both-edge IRQ types, chained IRQ dispatch, wake delegation, and suspend/resume restoration of output and interrupt registers.
