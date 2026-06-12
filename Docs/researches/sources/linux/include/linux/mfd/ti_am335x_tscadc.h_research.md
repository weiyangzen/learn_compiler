# Research: sources/linux/include/linux/mfd/ti_am335x_tscadc.h

## Purpose
This header defines the TI AM335x touchscreen/ADC MFD register map, step-engine helpers, FIFO/IRQ fields, and shared device data.

## Important APIs and Data Structures
The dominant symbol family is `CNTRLREG_TSC` across 196 lines. Representative macros/constants: `REG_RAWIRQSTATUS`, `REG_IRQSTATUS`, `REG_IRQENABLE`, `REG_IRQCLR`, `REG_IRQWAKEUP`, `REG_DMAENABLE_SET`, `REG_DMAENABLE_CLEAR`, `REG_CTRL`, `REG_ADCFSM`, `REG_CLKDIV`, `REG_SE`, `REG_IDLECONFIG`, `REG_CHARGECONFIG`, `REG_CHARGEDELAY`, `REG_STEPCONFIG`, `REG_STEPDELAY`, and 77 more. Enums and enum-style groups: none declared in this header. Defined structs: `ti_tscadc_data`, `ti_tscadc_dev`. Callable interfaces or inline helpers: `am335x_tsc_se_set_cache`, `am335x_tsc_se_set_once`, `am335x_tsc_se_clr`, `am335x_tsc_se_adc_done`, `ti_adc_with_touchscreen`.

## Control Flow
The touchscreen and ADC children coordinate through the shared step-enable cache. Setup code programs step configuration, enables one-shot or cached sequencer bits, handles FIFO/IRQ conditions, and clears ADC sequencing when touchscreen work completes.

## Dependencies
Direct includes are `linux/bitfield.h`, `linux/mfd/core.h`, `linux/units.h`. It references kernel-facing types such as `device`, `regmap`, `mfd_cell`, `titsc`, `adc_device`, `platform_device`.

## Integration Points
Integration points include IIO ADC consumers, touchscreen input handling, IRQ/FIFO processing, regmap access, and MFD cell setup for shared analog hardware.

## Risks
The header exposes a large hardware contract; off-by-one enum use, wrong variant tables, or stale register offsets can silently target the wrong hardware field. Interrupt status and mask bits must be kept aligned; acknowledging or masking the wrong bit can lose wake, fault, alarm, or power-button events. Timer/ADC sequencers can race with IRQ, DMA, or child-driver ownership if enable bits and cached state are not updated atomically.

## Test and Build Signals
Build and test signals include the header compiles for every enabled consumer; enum IDs remain in sync with driver tables; register masks are used with the expected regmap width and access permissions; call sites build against helper prototypes such as `am335x_tsc_se_set_cache`, `am335x_tsc_se_set_once`, `am335x_tsc_se_clr`, `am335x_tsc_se_adc_done`, `ti_adc_with_touchscreen`; IRQ-domain or regmap-IRQ tables deliver the expected named events.
