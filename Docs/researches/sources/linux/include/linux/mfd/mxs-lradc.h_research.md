# Research: sources/linux/include/linux/mfd/mxs-lradc.h

## Purpose

This header defines the shared hardware contract for the Freescale/NXP MXS low-resolution ADC MFD block. It covers register offsets, bit masks, channel limits, touchscreen/touch-button channel reservations, SoC variants, runtime configuration state, and a small helper for variant-specific IRQ masks.

## Important APIs/Data Structures

Important constants include channel limits (`LRADC_MAX_DELAY_CHANS`, `LRADC_MAX_MAPPED_CHANS`, `LRADC_MAX_TOTAL_CHANS`), the delay timer frequency, register offsets (`LRADC_CTRL0`, `LRADC_CTRL1`, `LRADC_CTRL2`, `LRADC_STATUS`, `LRADC_CH(n)`, `LRADC_DELAY(n)`, `LRADC_CTRL4`), and bitfield helpers such as `LRADC_CTRL1_LRADC_IRQ_EN(n)`, `LRADC_CH_NUM_SAMPLES(x)`, `LRADC_DELAY_TRIGGER(x)`, and `LRADC_CTRL4_LRADCSELECT(n, x)`.

`enum mxs_lradc_id` distinguishes `IMX23_LRADC` and `IMX28_LRADC`. `enum mxs_lradc_ts_wires` describes no touchscreen, 4-wire touchscreen, or 5-wire touchscreen operation. `struct mxs_lradc` stores the SoC variant, delay clock, buffered channel mask, touchscreen wiring, and touch-button use flag. `mxs_lradc_irq_mask()` returns the correct LRADC IRQ status mask for the selected SoC.

## Control Flow

The header supports control flows in LRADC child drivers. Setup code selects mapped channels through `LRADC_CTRL4`, configures sampling and accumulation through `LRADC_CH(n)`, schedules conversions through delay registers, enables interrupts through `LRADC_CTRL1`, and reads conversion values from `LRADC_CH_VALUE_MASK`. Touchscreen and touch-button users reserve shared channels using the `CHAN_MASK_*` constants so generic ADC sampling does not conflict with special modes.

## Dependencies

The header includes `<linux/bitops.h>`, `<linux/io.h>`, and `<linux/stmp_device.h>`. It also references `struct clk` through the `struct mxs_lradc` member, relying on including C files to provide clock framework declarations as needed.

## Integration Points

This is an MFD-facing header shared by LRADC core, IIO ADC, touchscreen, and touch-button functionality. The `struct mxs_lradc` state allows child drivers to coordinate reserved channels and SoC differences. The register helpers integrate with MMIO accessors and STMP-style register set/clear behavior in platform code.

## Risks

Channels 0 through 6 can be owned by touchscreen or touch-button modes, and sampling them as generic ADC inputs would conflict with physical switch settings. IMX23 and IMX28 have different plate-control bits and IRQ mask widths, so code must branch on `soc`. Many bitfield macros assume callers pass already bounded values; out-of-range inputs can be masked or shifted into unintended fields.

## Test/Build Signals

Build signals include successful compilation of MXS LRADC MFD, IIO, and touchscreen users. Runtime signals include correct IRQ mask selection for IMX23 versus IMX28, successful buffered sampling only on allowed channels, touchscreen detection on configured wire mode, and no conversion IRQs outside the SoC's valid IRQ mask.
