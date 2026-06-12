# Research: sources/linux/arch/arm/mach-s3c/devs.h

## Purpose
Declares the shared legacy Samsung platform-device inventory and the helper used to attach copied platform data.

## Important APIs/Data Structures
- `struct s3c24xx_uart_resources` packages a resource pointer plus count.
- Declares the exported UART resource arrays and UART device arrays.
- Declares all exported static platform devices referenced in `devs.c` and SoC-specific helper files.
- Declares `s3c_set_platdata()`, which clones platform data into a `platform_device`.

## Control Flow
No executable flow is defined here. Other files use these declarations to prepare devices before board initialization registers them.

## Dependencies
Depends on `linux/platform_device.h`.

## Integration Points
Used by `init.c`, `dev-uart*.c`, `dev-audio-s3c64xx.c`, and `devs.c` as the shared declaration hub.

## Risks
This header is the declaration contract for many static devices. Drift between declarations and definitions would create confusing link or probe failures.

## Test/Build Signals
Compile/link success across the Samsung machine files is the main signal.
