# Research: sources/linux/arch/mips/ath25/devices.c

## Purpose
This file owns the shared ath25 platform state and the common device-registration helpers, especially WMAC registration and early serial setup.

## Important APIs/Data Structures
- Global shared state: `struct ar231x_board_config ath25_board` and `enum ath25_soc_type ath25_soc`.
- `ath25_serial_setup()` configures an 8250-compatible early serial port.
- `ath25_add_wmac()` fills platform resources and registers an `ar231x-wmac` device.
- Initcalls: `ath25_register_devices()` and `ath25_arch_init()`.
- The `ath25_wmac[]` platform-device templates hold common board data and resource shapes.

## Control Flow
Common initcalls dispatch to either the AR5312 or AR2315 backend for device registration and architecture-specific setup. `ath25_serial_setup()` is called by backend code after it has derived the correct UART clock and IRQ mapping. `ath25_add_wmac()` takes a WMAC index, base address, and IRQ, patches the template resources, and registers the device with `ath25_board` as platform data.

## Dependencies
- Backend entry points from `ar5312.h` and `ar2315.h`.
- `ath25_platform.h` for the board-data structure consumed by the WMAC driver.
- Optional 8250 console support for early serial.

## Integration Points
This file is the common ath25 state container used by flash config discovery, SoC identification, and WMAC device registration. SoC backends feed it information; generic drivers consume the resulting platform devices.

## Risks
- `ath25_wmac` templates are mutable shared objects, so registration order and index correctness matter.
- Early serial setup is compiled conditionally; missing console support can make bring-up harder to debug without affecting correctness.

## Test/Build Signals
- Runtime signals include a correct `get_system_type()` string, working early serial, and presence of one or two `ar231x-wmac` devices as expected.
