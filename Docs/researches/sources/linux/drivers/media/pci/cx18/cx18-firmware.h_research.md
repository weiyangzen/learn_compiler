# Research: sources/linux/drivers/media/pci/cx18/cx18-firmware.h

## Purpose
This header exposes the firmware, power, and DDR initialization routines used by probe, first-open initialization, and removal.

## Important APIs/Data Structures
It declares `cx18_firmware_init()`, `cx18_halt_firmware()`, `cx18_init_memory()`, and `cx18_init_power()`, all operating on `struct cx18`.

## Control Flow
The header contains no executable logic. Probe calls power/memory helpers, first-open calls firmware init, and removal calls firmware halt.

## Dependencies
It relies on a visible `struct cx18` declaration from the including context.

## Integration Points
`cx18-driver.c` includes this file to order hardware initialization and teardown. The implementation in `cx18-firmware.c` also integrates with IRQ and mailbox setup.

## Risks
The prototypes are simple, but call ordering is not: power and memory must precede firmware and SCB-dependent communication. Header changes can affect the central driver lifecycle.

## Test/Build Signals
Successful build confirms definitions are linked. Runtime signals come from firmware init/halt logs and stable first-open behavior.
