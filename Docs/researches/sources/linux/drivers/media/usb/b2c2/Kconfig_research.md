# Research: sources/linux/drivers/media/usb/b2c2/Kconfig

## Purpose
This Kconfig file declares build options for the B2C2 FlexCop USB DVB driver and its debug support.

## Important APIs/data structures
`DVB_B2C2_FLEXCOP_USB` is the main tristate symbol for Technisat/B2C2 Air/Sky/Cable2PC USB devices. `DVB_B2C2_FLEXCOP_USB_DEBUG` enables debug support and selects the common `DVB_B2C2_FLEXCOP_DEBUG` symbol.

## Control flow
Configuration controls whether `flexcop-usb.c` is compiled as the `b2c2-flexcop-usb` object. Enabling debug exposes module debug output paths in the source.

## Dependencies
The main symbol depends on `DVB_CORE` and `I2C`, matching the FlexCop common DVB stack and tuner/frontend control needs.

## Integration points
The symbol is consumed by the local Makefile. Debug configuration gates logging macros in `flexcop-usb.c`.

## Risks
Debug selection must remain aligned with the common B2C2 FlexCop code outside this subset. Too few dependencies can expose missing common symbols; too many can hide otherwise valid USB DVB builds.

## Test/build signals
Build with `CONFIG_DVB_B2C2_FLEXCOP_USB=m` should produce `b2c2-flexcop-usb.ko`. A debug-enabled build should compile the `dprintk` and `debug_dump` paths and expose the `debug` module parameter behavior.
