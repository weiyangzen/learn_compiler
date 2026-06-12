# Research: sources/linux/drivers/platform/cznic/Kconfig

## Purpose
This Kconfig file defines platform support options for CZ.NIC Turris hardware, centered on the Turris Omnia MCU core driver and optional MCU feature blocks.

## Important APIs/Data Structures
The top-level menu symbol is `CZNIC_PLATFORMS`. Main driver symbol `TURRIS_OMNIA_MCU` enables the I2C MCU core. Optional feature symbols include `TURRIS_OMNIA_MCU_GPIO`, `TURRIS_OMNIA_MCU_SYSOFF_WAKEUP`, `TURRIS_OMNIA_MCU_WATCHDOG`, `TURRIS_OMNIA_MCU_TRNG`, `TURRIS_OMNIA_MCU_KEYCTL`, and helper `TURRIS_SIGNING_KEY`.

## Control Flow
Kconfig gates all choices behind `CZNIC_PLATFORMS`, which depends on `ARCH_MVEBU` or compile-test. The core MCU driver depends on Armada 38x or compile-test plus I2C. Feature symbols are visible only when the MCU core is enabled and add subsystem dependencies such as GPIOLIB, RTC, watchdog, hwrng, and keys.

## Dependencies
The options express dependencies on OF, GPIO IRQ chips, RTC class, watchdog core, hardware random support, Linux keyrings, and asymmetric key type support. `TURRIS_OMNIA_MCU_KEYCTL` selects `TURRIS_SIGNING_KEY`.

## Integration Points
These symbols drive the CZ.NIC Makefile composition, adding feature object files to the `turris-omnia-mcu` module and optionally building the shared signing-key helper.

## Risks
Most feature options default to `y` under the core, so enabling the core on broad configs can pull in several subsystem integrations. TRNG depends on GPIO because it obtains the MCU TRNG interrupt through the GPIO/IRQ layer. KEYCTL similarly depends on GPIO for the message-signed interrupt.

## Test/Build Signals
Build the core alone and with each feature symbol toggled. Configuration tests should verify dependency hiding for missing I2C, GPIOLIB, RTC, WATCHDOG, HW_RANDOM, and KEYS/ASYMMETRIC_KEY_TYPE support.
