# Research: sources/linux/include/dt-bindings/pinctrl/mt65xx.h

## Purpose
Provides common MediaTek pinctrl packing helpers, pull selector constants, and drive-strength values.

## Important APIs/Data Structures
The API includes `MTK_PIN_NO`, `MTK_GET_PIN_NO`, `MTK_GET_PIN_FUNC`, pull-up/pull-down R1/R0 selector constants, resistor selector constants, and drive strengths from 2 mA through 32 mA.

## Control Flow
SoC-specific MediaTek pin-function headers pack pin/function values with these macros. Drivers unpack the pin number/function and interpret pull or drive constants in pin configuration properties.

## Dependencies
Self-contained; used as a common dependency by MediaTek SoC pin-function headers.

## Integration Points
Integrated by MediaTek pinctrl DTS files and headers such as MT8188 and MT6779 pin-function tables.

## Risks
The packed pinmux format reserves low bits for function and shifts pin numbers by 8. Function values beyond the expected low-bit range or hand-built values can break extraction.

## Test/Build Signals
Signals include preprocessing of SoC pinfunc headers, driver decoding of pin/function pairs, and correct pull/drive-strength configuration.
