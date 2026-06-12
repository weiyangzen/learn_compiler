# Research: sources/linux/include/linux/mfd/intel_soc_pmic_bxtwc.h

## Purpose
This header defines Broxton Whiskey Cove PMIC I2C device addresses and register addresses for chip ID, charger, USB detection/path, wake sources, and thermal zones.

## Important APIs/Data Structures
The file is macro-only. It names three device addresses (`BXTWC_DEVICE1_ADDR`, `BXTWC_DEVICE2_ADDR`, `BXTWC_DEVICE3_ADDR`) and 16-bit register addresses for chip ID/version, charger IRQ/control/status, battery thermal zone, USB path/PHY/ID/source-detection/debug registers, wake-source registers, charger thermal throttle address/data, and thermal IRQ/zone high/low registers. `BXTWC_USBIDEN_MASK` defines the USB ID enable bit.

## Control Flow
Intel PMIC child drivers use these constants to read chip identity, configure charger and USB path behavior, inspect wake sources, and manage thermal zone thresholds/interrupt status through the shared PMIC regmap.

## Dependencies
It relies on standard integer constants only and is normally included alongside `intel_soc_pmic.h` and regmap access code.

## Integration Points
Broxton Whiskey Cove charger, USB/Type-C or extcon, thermal, wakeup, and PMIC core code include this register map to agree on cross-device I2C register addresses.

## Risks
Registers span multiple PMIC I2C device address spaces, so using the wrong address prefix targets a different internal block. USB path and charger control registers affect external power behavior. Thermal threshold registers must be programmed with the correct high/low pairing.

## Test/Build Signals
Build signal is compilation of BXT Whiskey Cove PMIC consumers. Runtime signals include readable chip ID/version, charger IRQ/status updates, USB ID/source detection, wake-source reporting, and thermal zone interrupt behavior.
