# Research: sources/linux/include/linux/mfd/stmfx.h

## Purpose
This header defines the ST MFX expander register map, IRQ layout, function IDs, and shared device object for GPIO and auxiliary functions.

## Important APIs and Data Structures
The dominant symbol family is `STMFX_REG` across 122 lines. Representative macros/constants: `MFD_STMFX_H`, `STMFX_REG_CHIP_ID`, `STMFX_REG_FW_VERSION_MSB`, `STMFX_REG_FW_VERSION_LSB`, `STMFX_REG_SYS_CTRL`, `STMFX_REG_IRQ_OUT_PIN`, `STMFX_REG_IRQ_SRC_EN`, `STMFX_REG_IRQ_PENDING`, `STMFX_REG_IRQ_ACK`, `STMFX_REG_IRQ_GPI_PENDING1`, `STMFX_REG_IRQ_GPI_PENDING2`, `STMFX_REG_IRQ_GPI_PENDING3`, `STMFX_REG_GPIO_STATE1`, `STMFX_REG_GPIO_STATE2`, `STMFX_REG_GPIO_STATE3`, `STMFX_REG_IRQ_GPI_SRC1`, and 36 more. Enums and enum-style groups: `stmfx_irqs`, `stmfx_functions`. Representative enum values: `STMFX_REG_IRQ_SRC_EN_GPIO`, `STMFX_REG_IRQ_SRC_EN_IDD`, `STMFX_REG_IRQ_SRC_EN_ERROR`, `STMFX_REG_IRQ_SRC_EN_TS_DET`, `STMFX_REG_IRQ_SRC_EN_TS_NE`, `STMFX_REG_IRQ_SRC_EN_TS_TH`, `STMFX_REG_IRQ_SRC_EN_TS_FULL`, `STMFX_REG_IRQ_SRC_EN_TS_OVF`, `STMFX_REG_IRQ_SRC_MAX`, `STMFX_FUNC_GPIO`, `STMFX_FUNC_ALTGPIO_LOW`, `STMFX_FUNC_ALTGPIO_HIGH`, and 2 more. Defined structs: `stmfx`. Callable interfaces or inline helpers: `stmfx_function_enable`, `stmfx_function_disable`.

## Control Flow
Consumers include the header, initialize any shared objects such as `stmfx`, then call exported helpers such as `stmfx_function_enable`, `stmfx_function_disable` around regmap or bus operations. The constants determine which register offsets, masks, and enum IDs are used for each runtime path.

## Dependencies
Direct includes are `linux/regmap.h`. It references kernel-facing types such as `stmfx_ddata`, `device`, `regmap`, `regulator`, `irq_domain`, `mutex`.

## Integration Points
Integration points include GPIO, keypad/input, touchscreen/ADC, PWM or rotator child drivers, IRQ domains, regmap/bus accessors, reset sequencing, and platform or firmware data.

## Risks
The main risk is treating these constants as generic when they are tied to specific silicon register layouts and bit meanings. Interrupt status and mask bits must be kept aligned; acknowledging or masking the wrong bit can lose wake, fault, alarm, or power-button events.

## Test and Build Signals
Build and test signals include the header compiles for every enabled consumer; enum IDs remain in sync with driver tables; register masks are used with the expected regmap width and access permissions; call sites build against helper prototypes such as `stmfx_function_enable`, `stmfx_function_disable`; IRQ-domain or regmap-IRQ tables deliver the expected named events.
