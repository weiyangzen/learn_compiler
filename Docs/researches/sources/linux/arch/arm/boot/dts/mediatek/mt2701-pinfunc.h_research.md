# Research: sources/linux/arch/arm/boot/dts/mediatek/mt2701-pinfunc.h

## Purpose
Provides generated-style symbolic pin multiplexing definitions for the MediaTek MT2701 SoC so DTS files can describe pin function selection without magic numbers.

## Important APIs/Data Structures
The key data structure is the macro family `MT2701_PIN_<n>_<name>__FUNC_<alt>`, each expanding to `(MTK_PIN_NO(pin) | function_selector)`. It also includes `<dt-bindings/pinctrl/mt65xx.h>`, which supplies `MTK_PIN_NO()` and related binding infrastructure.

## Control Flow
There is no executable control flow. DTS authors choose one of the macros per pin/function combination, and the resulting encoded value is consumed later by the MediaTek pinctrl driver through Device Tree properties.

## Dependencies
Depends on the generic MediaTek pinctrl binding header `dt-bindings/pinctrl/mt65xx.h` and on the MT2701 pinctrl driver understanding the numeric encoding of pin number plus mux function bits.

## Integration Points
This header is the symbolic contract between MT2701 DTS files and the runtime pinctrl driver. Board DTS files include it to express mux choices such as UART, I2S, PCIe, GPIO, and debug-monitor functions in a readable, reviewable form.

## Risks
Generated pin headers are mechanically large, so transcription or generation errors are hard to spot manually but can misroute hardware signals at runtime. The header must stay synchronized with the driver’s pin numbering and alternate-function encoding.

## Test/Build Signals
Build success means DTS compilation can resolve the macros. Functional validation usually appears at runtime through correctly working peripherals on boards that reference these symbols; pinctrl or DTS compile errors are early indicators of binding drift.
