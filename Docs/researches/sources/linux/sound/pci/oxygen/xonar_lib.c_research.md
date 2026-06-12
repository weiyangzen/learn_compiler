# Research: sources/linux/sound/pci/oxygen/xonar_lib.c

## Purpose
This file provides shared helper functions for Asus Xonar board models: output anti-pop enable/disable, external power detection, CS53x1 ADC mode GPIO programming, and generic GPIO-backed ALSA switch callbacks.

## Important APIs/Data Structures
Functions operate on `struct xonar_generic`, assumed at the start of model-private data. Public APIs include `xonar_enable_output()`, `xonar_disable_output()`, `xonar_init_ext_power()`, `xonar_init_cs53x1()`, `xonar_set_cs53x1_params()`, `xonar_gpio_bit_switch_get()`, and `xonar_gpio_bit_switch_put()`.

## Control Flow
Output enable sets the output GPIO as an output, sleeps for the model anti-pop delay, then sets data high. External power initialization enables the configured GPI/GPIO interrupt, adds `OXYGEN_INT_GPIO` to the interrupt mask, installs a model GPIO callback, and records current power state. CS53x1 parameter changes select single/double/quad mode GPIO bits based on sample rate. GPIO switch callbacks read or update `OXYGEN_GPIO_DATA`, with optional inversion.

## Dependencies
The file depends on `xonar.h`, Oxygen GPIO helpers/registers, ALSA controls, PCM parameters, and kernel delay/logging APIs.

## Integration Points
Used by Xonar CS43xx and PCM179x model files through `struct oxygen_model` callbacks and custom mixer controls. External power changes are dispatched from `oxygen_lib.c` GPIO work.

## Risks
Generic helpers depend on model-private layout. External power loss currently logs a critical message but does not stop active PCMs. GPIO inversion is encoded in `private_value`, so bit overlap must be avoided.

## Test/Build Signals
Build signal is successful linking of Xonar helper users. Runtime signals include delayed output enable, functional front-panel/HDMI/GPIO switches, external power notices, and correct ADC mode changes across sample rates.
