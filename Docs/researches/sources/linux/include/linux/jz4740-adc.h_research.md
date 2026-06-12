# Research: sources/linux/include/linux/jz4740-adc.h

## Purpose
`jz4740-adc.h` declares the shared configuration interface and register bit macros for Ingenic JZ4740 ADC multi-function-device cells.

## Important APIs and Data Structures
The public function is `jz4740_adc_set_config(struct device *dev, uint32_t mask, uint32_t val)`, used to update masked bits in a shared ADC configuration register. Macros define bits and fields such as `JZ_ADC_CONFIG_SPZZ`, `EX_IN`, `DNUM_MASK`, `DMA_ENABLE`, `XYZ_MASK`, `SAMPLE_NUM_MASK`, `CLKDIV_MASK`, and `BAT_MB`, with value-building helpers for DNUM, sample count, and clock divider.

## Control Flow
Consumer cells build a mask and value using the macros, then call `jz4740_adc_set_config()` on the parent ADC device. The implementation is external to this header.

## Dependencies
The header forward-declares `struct device` and relies on `uint32_t` and `BIT()` being available through includer context or common kernel includes.

## Integration Points
Touchscreen, battery, or ADC child drivers under the JZ4740 MFD can use this shared register interface rather than open-coding parent register updates.

## Risks
`JZ_ADC_CONFIG_XYZ_OFFSET(dnum)` expands `((xyz) << 13)`, using an undeclared macro parameter name; callers using it would fail to compile unless another `xyz` symbol exists accidentally. Field helpers do not mask input widths, so callers must constrain values before shifting.

## Test/Build Signals
Build signals come from JZ4740 ADC consumers compiling these macros. Runtime signals are correct ADC sample counts, clock divisors, DMA enablement, and no register-field bleed into adjacent configuration bits.
