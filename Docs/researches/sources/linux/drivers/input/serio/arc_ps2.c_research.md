# Research: sources/linux/drivers/input/serio/arc_ps2.c

## Purpose
Implements a two-port ARC FPGA PS/2 controller driver. It verifies the controller ID, maps two data/status register pairs, and registers two `SERIO_8042` ports.

## Important APIs/Data Structures
`struct arc_ps2_port` stores per-port data/status MMIO addresses and the serio port. `struct arc_ps2_data` stores both ports, base address, and interrupt/error counters. Main functions are `arc_ps2_check_rx()`, `arc_ps2_interrupt()`, `arc_ps2_write()`, `arc_ps2_create_port()`, and `arc_ps2_probe()`.

## Control Flow
Probe obtains a named IRQ, maps MMIO, reads and validates the controller ID, disables RX/TX interrupts on both ports, requests the shared IRQ, creates/registers two serio ports, and stores driver data. Open enables RX interrupt for a port; close clears it. The shared ISR checks both ports, reading available bytes until empty or timeout and forwarding parity/frame flags. Write polls for TX space before writing the low byte to the data register. Remove unregisters both ports and logs counters.

## Dependencies
Depends on platform device APIs, MMIO, IRQ handling, OF matching (`snps,arc_ps2`), and the serio core. Build inclusion is controlled by `CONFIG_SERIO_ARC_PS2`.

## Integration Points
Both ports are exposed as independent serio ports named `ARC PS/2 port0` and `ARC PS/2 port1`. Standard PS/2 keyboard/mouse drivers consume them through the serio bus.

## Risks
The RX error mapping treats frame error as `SERIO_PARITY` and buffer overflow as `SERIO_FRAME`, which may be intentional but is worth validating against hardware docs. The RX loop has a hard 1000-iteration stuck-hardware guard. Port creation manually unwinds already registered ports on failure.

## Test/Build Signals
Build signals include `module_platform_driver(arc_ps2_driver)` and OF match table. Runtime tests should cover ID mismatch rejection, two-port registration, shared IRQ dispatch, RX stuck warning, TX timeout, and clean unregister of both ports.
