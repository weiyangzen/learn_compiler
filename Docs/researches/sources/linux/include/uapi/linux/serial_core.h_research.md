# Research: sources/linux/include/uapi/linux/serial_core.h

## Purpose
`serial_core.h` exposes numeric UART port type identifiers shared by the serial core, low-level drivers, and userspace-visible serial descriptions.

## Important APIs/Data Structures
The header includes `linux/serial.h` and defines many `PORT_*` constants for UART implementations beyond the classic types, including SoC UARTs, 8250 variants, AMBA, Tegra, OMAP, MSM, STM32, SiFive, Sun, Renesas, and many others. `PORT_GENERIC` provides a fallback value.

## Control Flow
There is no executable flow. Drivers identify a port with one of these constants, and userspace may observe or configure port type through serial ioctls that include `serial_struct`.

## Dependencies
The header depends on `linux/serial.h` for the base serial ABI and port type namespace.

## Integration Points
Integration points include the kernel serial core, UART drivers, `setserial`-style utilities, diagnostic tooling, and architecture/platform serial setup.

## Risks
Port type numbers are ABI-visible and must not be renumbered. Adding new types requires avoiding collisions and ensuring userspace gracefully handles unknown values. Mislabeling a port can select incorrect driver quirks or FIFO behavior.

## Test/Build Signals
Signals include serial driver builds, `TIOCGSERIAL` output checks, userspace utility compatibility, and hardware bring-up tests that confirm expected UART type-specific behavior.

