# Research: sources/linux/drivers/iio/adc/mxs-lradc-adc.c

## Purpose

This file implements the general-purpose ADC IIO function for Freescale/NXP MXS LRADC MFD hardware on i.MX23 and i.MX28. It supports direct raw reads, selectable input scaling through the divide-by-two hardware bit, temperature calculation from two internal sensors, and triggered buffered sampling.

## Important APIs/Data Structures

- `struct mxs_lradc_adc` stores parent LRADC state, MMIO base, buffer, trigger, completion, spinlock, reference table, scale table, and divider bitmap.
- `mx23_lradc_chan_spec[]` and `mx28_lradc_chan_spec[]` define SoC-specific voltage/temp channels.
- `mxs_lradc_adc_read_single()` performs a direct single-channel conversion through virtual LRADC slot 0.
- `mxs_lradc_adc_write_raw()` toggles per-channel divide-by-two scaling.
- `mxs_lradc_adc_trigger_handler()` reads accumulated buffered samples and pushes them to IIO.
- `mxs_lradc_adc_validate_scan_mask()` rejects reserved touchscreen/touchbutton channels and oversubscribed mappings.

## Control Flow

Probe receives parent `struct mxs_lradc`, maps the child MMIO resource, initializes completion/spinlock, chooses channel/IRQ tables by SoC, resets the block, requests named IRQs from the parent OF node, registers an IIO trigger, sets up a triggered buffer, populates scale availability, initializes delay channel 0, and registers the IIO device. Direct raw reads claim direct mode, configure slot 0, apply divider state, enable IRQ, start conversion, wait up to one second for completion from the IRQ handler, read `LRADC_CH(0)`, disable IRQ, and release direct mode. Buffered mode maps active scan channels into virtual slots, configures delay channel 0 to accumulate five samples, starts delay kicks through the trigger, averages accumulated values in the trigger handler, and pushes timestamped buffers.

## Dependencies

- Parent MFD `mxs-lradc` data and register definitions.
- IIO trigger, buffer, sysfs, and direct-mode APIs.
- Platform IRQ names for i.MX23/i.MX28 LRADC interrupt lines.
- STMP reset helper and MMIO register layout from `<linux/mfd/mxs-lradc.h>`.

## Integration Points

The driver is a platform child named `mxs-lradc-adc` and uses its parent OF node for IRQ mapping. It shares hardware channels with LRADC touchscreen/touchbutton functions, so scan-mask validation consults parent reservation flags. It exposes per-channel `in_voltageX_scale_available` attributes and accepts scale writes to select divider state.

## Risks

- Raw and buffered modes are mutually exclusive through `iio_device_claim_direct()`; users may see `-EBUSY` when a buffer is active.
- Buffered scan masks must avoid parent-reserved channels and fit into available mapped slots.
- IRQ mapping uses named platform IRQs then `irq_of_parse_and_map()` against the parent node, so DT IRQ ordering/names are critical.
- The buffer push uses the full fixed buffer size, so channel layout and timestamp alignment must stay consistent.
- Temperature is derived as channel 9 minus channel 8 with fixed offset/scale constants.

## Test/Build Signals

Build with MXS LRADC MFD and IIO triggered-buffer support. Runtime tests should cover direct raw/scale reads, scale writes and `scale_available` attributes, temperature raw/scale/offset, buffer enable/disable with valid and invalid scan masks, IRQ completion for direct conversion, and remove cleanup of IIO device, delay channel, buffer, and trigger.
