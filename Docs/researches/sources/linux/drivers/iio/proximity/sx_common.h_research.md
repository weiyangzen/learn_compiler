# Research: sources/linux/drivers/iio/proximity/sx_common.h

## Purpose
`sx_common.h` declares the shared contract used by Semtech SAR/proximity drivers that delegate common IIO behavior to `sx_common.c`. It defines the common register/event/channel abstractions and exported function prototypes.

## Important APIs/Data Structures
`struct sx_common_ops` is the chip callback table for reading proximity data, checking identity, running compensation, waiting for samples without IRQs, and providing default register values. `struct sx_common_chip_info` describes chip register addresses, masks, offsets, channel counts, IIO channel arrays, and `iio_info`. `struct sx_common_data` is the runtime state owned by `sx_common_probe()`, including mutex, completion, I2C client, trigger, regmap, event/read bitmaps, proximity status, and scan buffer.

## Control Flow
The header itself has no executable flow, but it defines how chip drivers enter common code: provide a populated `sx_common_chip_info`, call `sx_common_probe()`, and reuse exported raw/event callbacks in their `iio_info`. Direct reads and event configuration then flow through common helpers using the chip callbacks and register metadata.

## Dependencies
The declarations depend on Linux IIO types, regulators, `regmap_config`, I2C clients, and standard integer/bit types. `SX_COMMON_MAX_NUM_CHANNELS` is fixed at four and is checked to fit in an unsigned long bitmap.

## Integration Points
The header is included by Semtech proximity drivers and by `sx_common.c`. Its exported event spec `sx_common_events[3]` provides rising, falling, and enable/value/hysteresis threshold event descriptors for channel specs.

## Risks
The contract relies on chip drivers accurately matching channel numbers to hardware phase bits. `SX_COMMON_MAX_NUM_CHANNELS` constrains shared buffered storage and bitmaps; a future chip with more channels needs structural changes. Callback failures propagate directly to IIO userspace, so callbacks must use compatible locking and endianness assumptions.

## Test/Build Signals
Build validation should ensure all drivers using this header import the `SEMTECH_PROX` namespace and initialize every required callback. Runtime validation is indirect through common-probe success, raw reads, events, and buffer samples in drivers using this interface.
