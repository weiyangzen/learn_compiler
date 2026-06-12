# Research: sources/linux/drivers/iio/light/iqs621-als.c

## Purpose
`iqs621-als.c` is the IIO ALS/proximity child driver for Azoteq IQS621 and IQS622 MFD devices. It exposes ALS range/light events on IQS621 and ALS/IR/proximity channels on IQS622.

## Important APIs/Data Structures
`struct iqs621_als_private` stores the parent `iqs62x_core`, IIO device, notifier, mutex, event-enable booleans, cached ALS/IR flags, IR flag mask, and cached thresholds. `iqs621_als_channels` and `iqs622_als_channels` provide different channel layouts for the two products. `iqs621_als_info` provides raw reads and event config/value callbacks.

## Control Flow
Probe obtains the parent MFD core, reads initial threshold registers, selects channel layout based on product number, initializes a notifier, registers it with the parent blocking notifier chain, and registers the IIO device. Raw reads use the parent regmap: intensity range reads mask flag bits, while light/proximity reads use raw little-endian 16-bit output registers. Event config updates parent global event masks and caches initial flags to detect edges. The notifier handles system reset by reinitializing thresholds and event masks, then compares new parent event data against cached flags and pushes light threshold, intensity range-change, or proximity threshold events.

## Dependencies
The driver depends on the IQS62x MFD core, parent regmap, parent notifier chain, IIO events, platform device binding, and mutexes. It registers as platform driver `iqs621-als` and has module alias `platform:iqs621-als`.

## Integration Points
The parent MFD supplies product identity, device name, masks, event register addresses, regmap, and notifier events. Userspace sees different channel/event ABI for IQS621 versus IQS622 and can read/write event threshold values.

## Risks
Event delivery depends on edge comparison with cached flags; missed notifier updates can suppress or duplicate events. IQS622 proximity threshold writes switch between prox and touch hardware thresholds based on requested value, changing `ir_flags_mask`. Reset reinitialization only unmasks events that are currently enabled in cached state.

## Test/Build Signals
Build with the IQS62x MFD and IIO events. Runtime tests should cover both product layouts, raw reads, light/range/proximity event enable toggles, threshold read/write scaling, parent reset notification, and notifier unregister cleanup.
