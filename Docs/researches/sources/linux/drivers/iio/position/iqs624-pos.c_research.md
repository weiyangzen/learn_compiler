# Research: sources/linux/drivers/iio/position/iqs624-pos.c

## Purpose
Implements an IIO angular position driver for Azoteq IQS624/625 devices exposed through the IQS62X MFD core.

## Important APIs/Data Structures
`struct iqs624_pos_private` stores the IQS62X core pointer, IIO device, notifier block, lock, event-enable state, and cached angle. `iqs624_pos_channels[]` defines one `IIO_ANGL` channel with raw/scale and a change event.

## Control Flow
Probe obtains the parent MFD core, allocates the IIO device, registers a blocking notifier, arranges devm notifier cleanup, and registers IIO. Raw reads fetch angular degrees or interval values depending on product. Event config reads/writes toggle hardware event masks and cache the current angle. Notifier callbacks reinitialize masks after reset or push IIO change events when enabled and angle changes.

## Dependencies
Depends on the IQS62X MFD core, regmap, blocking notifier chains, IIO events, and mutexes.

## Integration Points
Platform driver name and alias are `"iqs624-pos"`. It consumes parent core fields such as `prod_num`, `regmap`, `interval`, and notifier head.

## Risks
IQS624 and IQS625 encode position differently, so product checks are central. Event masks must be restored after system-reset notifications. Scale for IQS625 depends on `IQS624_INTERVAL_DIV` reads.

## Test/Build Signals
Build requires `MFD_IQS62X` unless compile-testing. Runtime tests should verify raw angle reads on both product families, scale calculation, event enable/disable, event delivery on angle changes, and reset reinitialization.
