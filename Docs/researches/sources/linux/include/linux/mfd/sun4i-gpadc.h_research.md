# Research: sources/linux/include/linux/mfd/sun4i-gpadc.h

## Purpose
This header defines Allwinner SUN4I/SUN6I/SUN8I GPADC/touchscreen register fields and the shared GPADC MFD state object.

## Important APIs and Data Structures
The dominant symbol family is `SUN4I_GPADC` across 97 lines. Representative macros/constants: `SUN4I_GPADC_CTRL0`, `SUN4I_GPADC_CTRL0_ADC_FIRST_DLY`, `SUN4I_GPADC_CTRL0_ADC_FIRST_DLY_MODE`, `SUN4I_GPADC_CTRL0_ADC_CLK_SELECT`, `SUN4I_GPADC_CTRL0_ADC_CLK_DIVIDER`, `SUN4I_GPADC_CTRL0_FS_DIV`, `SUN4I_GPADC_CTRL0_T_ACQ`, `SUN4I_GPADC_CTRL1`, `SUN4I_GPADC_CTRL1_STYLUS_UP_DEBOUNCE`, `SUN4I_GPADC_CTRL1_STYLUS_UP_DEBOUNCE_EN`, `SUN4I_GPADC_CTRL1_TOUCH_PAN_CALI_EN`, `SUN4I_GPADC_CTRL1_TP_DUAL_EN`, `SUN4I_GPADC_CTRL1_TP_MODE_EN`, `SUN4I_GPADC_CTRL1_TP_ADC_SELECT`, `SUN4I_GPADC_CTRL1_ADC_CHAN_SELECT`, `SUN4I_GPADC_CTRL1_ADC_CHAN_MASK`, and 42 more. Enums and enum-style groups: none declared in this header. Defined structs: `sun4i_gpadc_dev`.

## Control Flow
There is no executable control flow in this header; it is a declarative hardware contract. Runtime flow is driven by MFD/core and child drivers that include it, select enum IDs, then read, update, or mask the listed registers through their bus/regmap layer.

## Dependencies
The header has no direct include dependencies and relies on consumers or forward declarations for surrounding kernel types. It references kernel-facing types such as `device`, `regmap`, `regmap_irq_chip_data`.

## Integration Points
Integration points include IIO ADC consumers, touchscreen input handling, IRQ/FIFO processing, regmap access, and MFD cell setup for shared analog hardware.

## Risks
The main risk is treating these constants as generic when they are tied to specific silicon register layouts and bit meanings. Interrupt status and mask bits must be kept aligned; acknowledging or masking the wrong bit can lose wake, fault, alarm, or power-button events.

## Test and Build Signals
Build and test signals include the header compiles for every enabled consumer; enum IDs remain in sync with driver tables; register masks are used with the expected regmap width and access permissions; IRQ-domain or regmap-IRQ tables deliver the expected named events.
