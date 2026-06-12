# Research: sources/linux/include/linux/mfd/stmpe.h

## Purpose
This header defines the STMPExxxx MFD interface for GPIO, keypad, touchscreen/ADC, PWM, and rotator blocks.

## Important APIs and Data Structures
The dominant symbol family is `STMPE_IDX` across 163 lines. Representative macros/constants: `STMPE_SAMPLE_TIME`, `STMPE_MOD_12B`, `STMPE_REF_SEL`, `STMPE_ADC_FREQ`, `STMPE_AVE_CTRL`, `STMPE_DET_DELAY`, `STMPE_SETTLING`, `STMPE_FRACTION_Z`, `STMPE_I_DRIVE`, `STMPE_OP_MODE`, `STMPE811_REG_ADC_CTRL1`, `STMPE811_REG_ADC_CTRL2`, `STMPE_GPIO_NOREQ_811_TOUCH`. Enums and enum-style groups: `stmpe_block`, `stmpe_partnum`, `anonymous enum`. Representative enum values: `STMPE_BLOCK_GPIO`, `STMPE_BLOCK_KEYPAD`, `STMPE_BLOCK_TOUCHSCREEN`, `STMPE_BLOCK_ADC`, `STMPE_BLOCK_PWM`, `STMPE_BLOCK_ROTATOR`, `STMPE610`, `STMPE801`, `STMPE811`, `STMPE1600`, `STMPE1601`, `STMPE1801`, and 41 more. Defined structs: `stmpe`. Callable interfaces or inline helpers: `stmpe_reg_write`, `stmpe_reg_read`, `stmpe_set_bits`, `stmpe_enable`, `stmpe_disable`, `stmpe811_adc_common_init`.

## Control Flow
Consumers include the header, initialize any shared objects such as `stmpe`, then call exported helpers such as `stmpe_reg_write`, `stmpe_reg_read`, `stmpe_set_bits`, `stmpe_enable`, `stmpe_disable`, `stmpe811_adc_common_init` around regmap or bus operations. The constants determine which register offsets, masks, and enum IDs are used for each runtime path.

## Dependencies
Direct includes are `linux/mutex.h`. It references kernel-facing types such as `device`, `regulator`, `stmpe_variant_info`, `stmpe_client_info`, `stmpe_platform_data`, `mutex`, `irq_domain`.

## Integration Points
Integration points include GPIO, keypad/input, touchscreen/ADC, PWM or rotator child drivers, IRQ domains, regmap/bus accessors, reset sequencing, and platform or firmware data.

## Risks
The main risk is treating these constants as generic when they are tied to specific silicon register layouts and bit meanings.

## Test and Build Signals
Build and test signals include the header compiles for every enabled consumer; enum IDs remain in sync with driver tables; register masks are used with the expected regmap width and access permissions; call sites build against helper prototypes such as `stmpe_reg_write`, `stmpe_reg_read`, `stmpe_set_bits`, `stmpe_enable`, `stmpe_disable`, and 1 more.
