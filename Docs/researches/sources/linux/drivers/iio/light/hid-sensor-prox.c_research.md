# Research: sources/linux/drivers/iio/light/hid-sensor-prox.c

## Purpose
`hid-sensor-prox.c` exposes HID human presence, proximity, and attention reports through IIO. Channels are created dynamically from the HID report descriptor.

## Important APIs/Data Structures
`struct prox_state` stores HID callbacks, common attributes, per-channel HID attribute info, dynamic IIO channels, channel-to-usage mapping, sample storage, per-channel scale data, scan mask, and channel count. `prox_usage_ids` lists the HID usages in preference order. `PROX_CHANNEL()` builds proximity or attention channel templates, and `prox_info` handles raw reads and writable common controls.

## Control Flow
Probe parses common HID attributes, discovers available report fields in `prox_parse_report()`, builds channels and scale metadata, sets IIO metadata, creates the HID trigger, registers the IIO device, and registers callbacks. Raw or processed direct reads validate the scan index, power the sensor, fetch the mapped HID usage/report synchronously, scale attention values by 100, and power the sensor down. Capture callbacks locate the channel by usage, unpack 1-, 2-, or 4-byte samples, apply the attention multiplier, and store data. Event callback pushes the stored sample array to IIO buffers when the common data-ready flag is set.

## Dependencies
The driver depends on HID sensor hub, shared HID sensor trigger helpers, IIO buffer support, and the IIO HID namespace. Platform IDs are `HID-SENSOR-200011` and `HID-SENSOR-LISS-0226`.

## Integration Points
Userspace receives proximity raw channels for presence/proximity and an attention processed channel when present. Sample frequency and hysteresis are delegated to HID common helpers. Available scan masks are created from detected usages.

## Risks
No timestamp channel is appended here, unlike the ALS HID driver. Sample storage is an array of `u32` values pushed as a block, so any channel type or storage-bit change must keep buffer layout consistent. Attention scaling by 100 appears in both direct reads and captured samples and must remain consistent.

## Test/Build Signals
Build with HID sensor hub and IIO HID support. Runtime tests should cover descriptors with one, two, and all three usages, direct reads, sample-frequency/hysteresis writes, buffered callback delivery, attention scaling, and cleanup of callbacks and triggers.
