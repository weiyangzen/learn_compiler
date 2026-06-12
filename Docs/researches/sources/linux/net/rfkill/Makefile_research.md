# Research: sources/linux/net/rfkill/Makefile

## Purpose
This Makefile describes how rfkill objects are built from the Kconfig selections. It composes the core rfkill module and conditionally includes input and GPIO support.

## Important APIs and Data Structures
- `rfkill-y += core.o` makes `core.c` mandatory for the `rfkill` object.
- `rfkill-$(CONFIG_RFKILL_INPUT) += input.o` conditionally links input hotkey support into the core rfkill object.
- `obj-$(CONFIG_RFKILL) += rfkill.o` builds the core subsystem.
- `obj-$(CONFIG_RFKILL_GPIO) += rfkill-gpio.o` builds the separate GPIO platform driver.

## Control Flow
Kbuild expands object lists based on configuration. The input bridge is not a separate module; when enabled, it becomes part of `rfkill.o`. The GPIO driver is controlled independently and can be built as its own module or built-in object according to `CONFIG_RFKILL_GPIO`.

## Dependencies
The file depends on Kbuild conventions and symbols declared in `Kconfig`. Source-level dependencies are in `core.c`, `input.c`, and `rfkill-gpio.c`.

## Integration Points
This file connects the Kconfig choices to the implementation files in this work item. It ensures `core.c` always provides exported rfkill APIs, optionally adds the input handler hooks used by `core.c`, and leaves the platform GPIO driver separately loadable.

## Risks
Because `input.o` links into `rfkill.o`, init/exit ordering must match the core's `CONFIG_RFKILL_INPUT` guarded calls. A mistaken object assignment could split expected symbols across modules or omit the input handler from the core.

## Test and Build Signals
Build signals are generated objects: `rfkill.o` containing `core.o`, optional `input.o`, and optional `rfkill-gpio.o`. Link success verifies that guarded calls such as `rfkill_handler_init()` match the selected object set.
