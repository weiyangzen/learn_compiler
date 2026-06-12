# Research: sources/linux/drivers/mfd/ti_am335x_tscadc.c

## Purpose

This file is the TI AM335x/AM437x touchscreen, magnetic reader, and ADC MFD parent driver. It maps the TSC_ADC subsystem, manages shared sequencer enable bits, configures clocks and control registers, creates touchscreen/magnetic and ADC child devices, and handles runtime/suspend state.

## Important APIs/Data Structures

- `tscadc_regmap_config` defines the 32-bit MMIO regmap.
- Exported sequencer helpers include `am335x_tsc_se_set_cache()`, `am335x_tsc_se_set_once()`, `am335x_tsc_se_adc_done()`, and `am335x_tsc_se_clr()`.
- `am335x_tscadc_need_adc()` waits for sequencer availability before one-shot ADC use.
- `tscadc_idle_config()` programs idle step configuration.
- `ti_tscadc_probe()` parses DT, validates channel counts, configures hardware, and creates children.
- `tscdata` and `magdata` describe AM335x touchscreen+ADC and AM437x magnetic+ADC variants.

## Control Flow

Probe allocates state, requires a DT node, reads match data, parses touchscreen or magnetic channel use plus ADC channels, validates channel and step limits, obtains IRQ and MMIO resource, initializes regmap, initializes locks and waitqueue, enables runtime PM, obtains the functional clock, programs clock divider and control bits, writes idle config, enables the subsystem, fills MFD cells for the optional secondary feature and ADC, and calls `mfd_add_devices()`.

Sequencer helper functions serialize `REG_SE` updates with `reg_lock`. Cached step bits are written immediately unless ADC one-shot use is active or waiting. One-shot ADC users wait for the sequencer to idle, program a temporary `REG_SE`, then restore cached bits through `am335x_tsc_se_adc_done()`.

## Dependencies

The file depends on platform devices, OF parsing, clocks, PM runtime, MMIO regmap, spinlocks, waitqueues, MFD core, and TI TSCADC register definitions from `<linux/mfd/ti_am335x_tscadc.h>`.

## Integration Points

Child ADC, touchscreen, or magnetic drivers receive a pointer to the parent `struct ti_tscadc_dev` as platform data and share IRQ, regmap, sequencer state, and clock settings. The driver binds to `"ti,am3359-tscadc"` and `"ti,am4372-magadc"`.

## Risks

The ADC child node is not checked for NULL before `of_property_for_each_u32()`, so malformed DT can fail unexpectedly. `pm_runtime_get_sync()` return value is not checked. The misspelled legacy `"ti,coordiante-readouts"` property is still accepted, which preserves compatibility but can mask DT typos. Shared sequencer correctness depends on child drivers calling the exported done/clear helpers in balanced order.

## Test/Build Signals

Build signals include exported sequencer symbols and both variant data paths. Runtime tests should cover DT channel validation, clock divider programming, child creation for ADC-only and touchscreen+ADC configurations, one-shot ADC sequencing under concurrent cached steps, suspend wake behavior, resume reinitialization, and removal clearing `REG_SE`.
