# Research: sources/linux/include/linux/sm501-regs.h

## Purpose
This header defines register offsets and bit fields for the Silicon Motion SM501 multifunction graphics/controller chip. It is a hardware map consumed by SM501 core, framebuffer, GPIO, I2C, USB, UART, 2D, and display-related drivers.

## Important APIs/Data Structures
The file is macro-only. It defines top-level register offsets such as `SM501_SYSTEM_CONTROL`, `SM501_MISC_CONTROL`, IRQ registers, clock/gate registers, device ID masks, GPIO/I2C/SSP/UART/USB/display-controller base offsets, and 2D/CSC engine offsets. It also defines bit fields for system control, misc control, clock source selection, gate IDs, display panel/CRT control, address/fifo fields, hardware cursor enable, pixel formats, and engine status.

## Control Flow
There is no executable control flow in this header. Driver control flow consists of computing MMIO addresses from these offsets, reading current register values, applying bit masks, and writing modified values to configure power gates, clocks, display timing, framebuffer addresses, IRQ state, GPIO, and acceleration engines.

## Dependencies
The header has no include dependencies and relies on consumers to provide MMIO read/write helpers, device memory bases, and locking around shared register access.

## Integration Points
`sm501.h` platform data and SM501 drivers use these constants to configure board-specific initialization, framebuffer routing, power management, GPIO/I2C pins, and display controller behavior. The constants also provide a shared vocabulary between the SM501 MFD core and child drivers.

## Risks
Incorrect offsets or bit masks can write to the wrong hardware register, corrupt display timings, break clock/power gating, or acknowledge/mask interrupts incorrectly. Shared registers such as misc control require coordinated read-modify-write operations to avoid races between child drivers.

## Test/Build Signals
Build signals are SM501 driver compilation across architectures using this header. Runtime signals include correct device ID detection, stable display output, working GPIO/I2C/USB/UART child devices, expected IRQ behavior, and no register-access faults on SM501 hardware.
