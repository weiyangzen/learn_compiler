# Research: sources/linux/include/linux/mfd/ucb1x00.h

## Purpose
This header defines the UCB1x00 companion-chip MFD interface for GPIO, interrupts, touchscreen, ADC, audio/telecom divisors, platform reset callbacks, and child driver registration.

## Important APIs/data structures
Register definitions cover I/O data/direction, interrupt edge/status/clear, telecom/audio control, touchscreen control, ADC control/data, ID, and mode. `struct ucb1x00` holds MCP transport, IRQ state, ADC mutex, I/O locks/cache, device object, child lists, and GPIO chip. `struct ucb1x00_driver` and `struct ucb1x00_dev` implement a child-driver bus. Inline helpers wrap MCP clock enable/disable, register read/write, and divisor programming. APIs control GPIO, ADC, and driver registration.

## Control flow
Child drivers register with `ucb1x00_register_driver()`, receive add/remove/suspend/resume callbacks, enable the MCP clock, perform register or ADC operations, then disable the clock. IRQ state is cached under locks.

## Dependencies
It includes device, MCP, GPIO, GPIO driver, and mutex headers, and uses list heads, spinlocks, and raw spinlocks.

## Integration points
Touchscreen, GPIO, audio/telecom, ADC, and platform reset code integrate through the shared `ucb1x00` state and child-driver callbacks.

## Risks
Register access requires the SIB/MCP clock to be running; callers must balance enable/disable. ADC and I/O operations have separate locks, so cross-subsystem ordering should avoid deadlocks.

## Test/build signals
Build signals include child drivers compiling against the registration API. Runtime signals include correct chip ID detection, GPIO direction/value changes, ADC data validity, touchscreen interrupts, and suspend/resume reset callbacks.
