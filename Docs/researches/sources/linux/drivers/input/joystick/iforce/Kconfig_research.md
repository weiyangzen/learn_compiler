# Research: sources/linux/drivers/input/joystick/iforce/Kconfig

## Purpose
This Kconfig fragment defines the build-time configuration for I-Force force-feedback joysticks and wheels. It separates the common I-Force core from USB and RS232/serio transport support.

## Important APIs/data structures
The important symbols are `JOYSTICK_IFORCE`, `JOYSTICK_IFORCE_USB`, and `JOYSTICK_IFORCE_232`. The base symbol is a tristate depending on `INPUT && INPUT_JOYSTICK`. USB transport depends on `JOYSTICK_IFORCE && USB`, and serial transport depends on `JOYSTICK_IFORCE && SERIO`.

## Control flow
Kconfig selection starts with the common `JOYSTICK_IFORCE` entry. Users must enable at least one transport option for usable hardware support. The help text states the common module name is `iforce`, while USB and serial support are separate transport choices.

## Dependencies
The file depends on the surrounding input joystick Kconfig menu and on kernel Kconfig dependency resolution. Serial use also depends operationally on inputattach, as referenced in the help text.

## Integration points
The symbols feed `iforce/Makefile`, which builds the common object and transport modules according to the selected configuration. Documentation links point to joystick and force-feedback input documentation.

## Risks
The base option can be enabled without either transport, producing common code with no useful hardware path. Users may also expect the base `iforce` module to include transports, but the Makefile builds USB/serial as separate objects.

## Test/build signals
Configuration tests should cover built-in and module combinations for common, USB, and serial symbols. A useful build check is that enabling only USB or only serial pulls in the common I-Force dependency and produces the expected object set.
