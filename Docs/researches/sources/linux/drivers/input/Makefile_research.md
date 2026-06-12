# Research: sources/linux/drivers/input/Makefile

## Purpose
This Makefile maps input subsystem Kconfig symbols to built objects and subdirectories.

## Important APIs/Data Structures
The core target is `input-core.o`, built from `input.o`, `input-compat.o`, `input-mt.o`, `input-poller.o`, `ff-core.o`, `touchscreen.o`, and `touch-overlay.o` when `CONFIG_INPUT` is enabled.

Other object mappings include `ff-memless.o`, `sparse-keymap.o`, `matrix-keymap.o`, `vivaldi-fmap.o`, `input-leds.o`, `mousedev.o`, `joydev.o`, `evdev.o`, `apm-power.o`, and the `rmi4/` directory. It also descends into keyboard, mouse, joystick, tablet, touchscreen, misc, and tests subdirectories based on their symbols.

## Control Flow
Kbuild evaluates each `obj-$(CONFIG_...)` assignment and either includes objects in the built-in tree or emits modules. The `input-core-y` variable composes the multi-object input core.

## Dependencies
This file depends on symbols declared in `drivers/input/Kconfig` and subordinate input Kconfig files. It also assumes the listed source files and subdirectories exist in the input driver tree.

## Integration Points
This is the build integration point for `apm-power.c` via `CONFIG_INPUT_APMPOWER` and for the broader input core used by many drivers. It connects Kconfig choices to actual compiled code.

## Risks
Adding or removing source files from `input-core-y` changes the core input module ABI and build surface. Incorrect `obj-$(...)` mappings can silently omit drivers or compile them under the wrong configuration.

## Test/Build Signals
Build with `CONFIG_INPUT=y` should produce `input-core.o` from all listed core objects. Enabling `CONFIG_INPUT_APMPOWER=m` should produce `apm-power.ko`. Enabling `CONFIG_INPUT_KUNIT_TEST` should descend into `tests/`.
