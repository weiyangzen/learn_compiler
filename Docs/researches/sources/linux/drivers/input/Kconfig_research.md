# Research: sources/linux/drivers/input/Kconfig

## Purpose
This Kconfig file defines the top-level input subsystem configuration menu, core input layer option, common input support libraries, userland input interfaces, KUnit tests, the APM power bridge, and links to input device-driver submenus.

## Important APIs/Data Structures
Important symbols include `INPUT`, `INPUT_LEDS`, `INPUT_FF_MEMLESS`, `INPUT_SPARSEKMAP`, `INPUT_MATRIXKMAP`, `INPUT_VIVALDIFMAP`, `INPUT_MOUSEDEV`, `INPUT_MOUSEDEV_PSAUX`, `INPUT_MOUSEDEV_SCREEN_X`, `INPUT_MOUSEDEV_SCREEN_Y`, `INPUT_JOYDEV`, `INPUT_EVDEV`, `INPUT_KUNIT_TEST`, and `INPUT_APMPOWER`.

The file also sources subordinate Kconfig files for keyboard, mouse, joystick, tablet, touchscreen, misc, RMI4, serio, and gameport support.

## Control Flow
Kconfig presents `menu "Input device support"`, defines `INPUT`, conditionally exposes most options inside `if INPUT`, then sources device-driver submenus. A separate `Hardware I/O ports` menu sources serio and gameport configuration outside the `if INPUT` block.

## Dependencies
Individual options express subsystem dependencies: `INPUT_LEDS` depends on `LEDS_CLASS`, `INPUT_KUNIT_TEST` depends on `INPUT && KUNIT`, and `INPUT_APMPOWER` depends on `INPUT && APM_EMULATION`. The sourced submenus depend on their own files.

## Integration Points
The symbols declared here are consumed by `sources/linux/drivers/input/Makefile`. `INPUT_APMPOWER` specifically controls compilation of `apm-power.o`, while interface symbols control `mousedev.o`, `joydev.o`, and `evdev.o`.

## Risks
Kconfig dependency mistakes can expose drivers without required infrastructure or hide expected interfaces. Since `INPUT` defaults to enabled, changes can have broad build coverage impact. Hidden library options like `INPUT_VIVALDIFMAP` are intended for selection by drivers and should not become user-facing without a reason.

## Test/Build Signals
Configuration tests should verify expected visibility under `EXPERT`, `KUNIT`, `LEDS_CLASS`, and `APM_EMULATION`. Build signals come from the Makefile selecting the correct objects for each enabled symbol.
