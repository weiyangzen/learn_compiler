# Research: sources/linux/sound/drivers/mpu401/Makefile

## Purpose

`mpu401/Makefile` maps MPU-401 ALSA Kconfig symbols to their Kbuild module objects. It builds the generic MPU-401 platform/PnP driver and the reusable MPU-401 UART rawmidi helper library.

## Important APIs/Data Structures

- `snd-mpu401-y := mpu401.o` defines the user-facing generic MPU-401 driver module composition.
- `snd-mpu401-uart-y := mpu401_uart.o` defines the UART helper module composition.
- `obj-$(CONFIG_SND_MPU401_UART) += snd-mpu401-uart.o` builds the reusable UART implementation.
- `obj-$(CONFIG_SND_MPU401) += snd-mpu401.o` builds the generic MPU-401 driver.

## Control Flow

Kbuild evaluates the two module composition variables and emits object targets based on Kconfig. `SND_MPU401` selects `SND_MPU401_UART` in the parent Kconfig, so enabling the generic driver should also build the UART helper. Other sound drivers can enable only `SND_MPU401_UART` when they need the helper without the generic platform/PnP driver.

## Dependencies

- Consumes `CONFIG_SND_MPU401` and `CONFIG_SND_MPU401_UART` from `sources/linux/sound/drivers/Kconfig`.
- Depends on the parent `sound/drivers/Makefile` recursing into the `mpu401/` directory.
- Source files depend on ALSA rawmidi/core and, for `mpu401.c`, optional PnP infrastructure.

## Integration Points

- Produces module names `snd-mpu401` and `snd-mpu401-uart`.
- `mpu401.c` calls the exported `snd_mpu401_uart_new()` implemented by `mpu401_uart.c`.
- Other ALSA hardware drivers can link against `snd-mpu401-uart` via `SND_MPU401_UART`.

## Risks

- If `SND_MPU401` stopped selecting `SND_MPU401_UART`, the generic driver would fail to link.
- Renaming modules or source files requires corresponding Kconfig help and symbol updates.
- Because the UART helper is separately selectable, it must not depend on generic driver-only objects.

## Test/Build Signals

- Build with `CONFIG_SND_MPU401_UART=m` should produce only `snd-mpu401-uart`.
- Build with `CONFIG_SND_MPU401=m` should produce both `snd-mpu401` and `snd-mpu401-uart`.
- Link validation should confirm `snd_mpu401_uart_new()` and interrupt helper exports resolve for users.
