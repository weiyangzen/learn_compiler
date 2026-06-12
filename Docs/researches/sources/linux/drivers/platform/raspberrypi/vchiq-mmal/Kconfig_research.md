# Research: sources/linux/drivers/platform/raspberrypi/vchiq-mmal/Kconfig

## Purpose
This Kconfig file defines the MMAL-over-VCHIQ service option for BCM2835-class Raspberry Pi multimedia support.

## Important APIs/Data Structures
- `config BCM2835_VCHIQ_MMAL` is a tristate option named `BCM2835 MMAL VCHIQ service`.
- It depends on `BCM2835_VCHIQ`.

## Control Flow
When the parent Raspberry Pi VCHIQ option is enabled, this symbol can be selected as built-in or module. Kbuild then enters the `vchiq-mmal` Makefile and builds the MMAL VCHIQ object.

## Dependencies
The option depends directly on the VCHIQ core. Its help text describes the MMAL API over VCHIQ as the VideoCore multimedia service interface.

## Integration Points
The parent Raspberry Pi Kconfig sources this file. The local Makefile uses `CONFIG_BCM2835_VCHIQ_MMAL` to build `bcm2835-mmal-vchiq.o`.

## Risks
The help text mentions a default relationship to the BCM2835 camera host, but this file does not encode a `default` or `select`, so actual enablement depends on other Kconfig locations or user choice. MMAL cannot build without VCHIQ.

## Test/Build Signals
Expected build signal is `CONFIG_BCM2835_VCHIQ_MMAL=m/y` causing `drivers/platform/raspberrypi/vchiq-mmal/` to build after VCHIQ support is enabled.
