# Research: sources/linux/arch/powerpc/platforms/embedded6xx/ls_uart.c

## Purpose
Implements low-level access to the AVR-attached UART used on Linkstation-class systems for watchdog kicking and power-control commands. It is a small board-control transport rather than a general serial driver.

## Important APIs/Data Structures
Exports `avr_uart_configure()` and `avr_uart_send()`. The file tracks MMIO state in `avr_addr` and `avr_clock`, and uses a scheduled work item `wd_work` with `wd_stop()` to periodically stop the watchdog during initialization.

## Control Flow
Initialization locates the AVR OF node, maps its register resource, records the clock, and schedules watchdog-stopping work. `avr_uart_configure()` programs the baud divisor from `avr_clock`, while `avr_uart_send()` waits for the transmit-ready bit and pushes one character to the AVR command interface.

## Dependencies
Depends on OF resource lookup, MMIO accessors, workqueue support, and board-specific AVR register semantics. It is built alongside Linkstation support through the local `Makefile`.

## Integration Points
Consumed by `linkstation.c`, which uses the exported functions to send reset and shutdown commands. It is effectively the hardware-control backend for platform power-management behavior on these systems.

## Risks
The code assumes the AVR is present, clocked correctly, and responds to fixed register semantics; otherwise restart and power-off paths degrade into infinite loops. The watchdog handling is also platform-specific and fragile if timing or UART status bits differ across models.

## Test/Build Signals
Build signal is successful linkage with the Linkstation board file. Runtime signal is that AVR commands complete, watchdog shutdown works during init, and restart/power-off sequences actually reach external board-control hardware.
