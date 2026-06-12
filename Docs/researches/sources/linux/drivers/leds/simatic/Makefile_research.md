# Research: sources/linux/drivers/leds/simatic/Makefile

## Purpose
This Makefile maps the SIMATIC IPC LED Kconfig symbols to the objects that implement legacy I/O-port LED support and the GPIO-backed board variants.

## Important APIs/Data Structures
The file uses kernel `obj-$(CONFIG_...)` build rules. GPIO variants include the shared `simatic-ipc-leds-gpio-core.o` plus one board-specific object.

## Control Flow
When `CONFIG_LEDS_SIEMENS_SIMATIC_IPC` is enabled, `simatic-ipc-leds.o` is built. When a GPIO variant is enabled, the shared GPIO core is built together with the Apollo Lake, F7188x, or Elkhart Lake wrapper.

## Dependencies
Dependencies are expressed in Kconfig, while this file assumes the selected symbols are valid. The GPIO variants all depend on the shared exported helper functions from `simatic-ipc-leds-gpio-core.c`.

## Integration Points
It integrates the SIMATIC subdirectory into the LED driver build, producing built-in objects or modules according to tristate selection. The repeated inclusion of `simatic-ipc-leds-gpio-core.o` is intentional because each variant needs the shared probe/remove helpers.

## Risks
If more than one GPIO variant is built as built-in, the shared core object is referenced by multiple `obj-y` lines. Kernel kbuild normally de-duplicates built-in objects in a directory, but changes to object grouping should avoid creating duplicate symbol definitions.

## Test/Build Signals
Expected build outputs are `simatic-ipc-leds.o`, `simatic-ipc-leds-gpio-core.o`, and the selected platform wrapper object. A successful modpost confirms the wrapper modules resolve `simatic_ipc_leds_gpio_probe()` and `simatic_ipc_leds_gpio_remove()`.
