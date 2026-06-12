# Research: sources/linux/drivers/iio/afe/iio-rescale.c

## Purpose

This file implements the generic IIO rescale AFE driver. It consumes one source IIO channel and exposes a derived channel whose scale and optional offset model board-level circuits such as shunts, dividers, current-sense amplifiers, RTDs, and temperature transducers.

## Important APIs/Data Structures

- `struct rescale` and `struct rescale_cfg` come from `<linux/iio/afe/rescale.h>` and hold source channel, output channel, numerator, denominator, offset, variant config, and copied ext-info.
- `rescale_process_scale()` and `rescale_process_offset()` are exported in namespace `IIO_RESCALE` for shared scale math.
- `rescale_cfg[]` maps compatible variants to output IIO type and property parser.
- `rescale_info` implements raw, scale, offset, and available raw reads.

## Control Flow

Probe obtains the source IIO channel, allocates private storage with optional copied ext-info, initializes default scale factors, runs the variant property parser, validates numerator/denominator, configures the derived channel from the source channel capabilities, and registers a one-channel IIO device. Raw reads pass through to source raw or processed reads. Scale reads combine source scale with the rescaler ratio while preserving the best IIO value format. Offset reads transform the rescaler offset back into raw-domain units using the source scale and offset.

## Dependencies

The driver depends on platform devices, firmware properties, IIO consumer APIs, IIO channel metadata helpers, GCD/math helpers, and the exported rescale header contract.

## Integration Points

OF compatibles include `current-sense-amplifier`, `current-sense-shunt`, `voltage-divider`, `temperature-sense-rtd`, and `temperature-transducer`. Downstream users see a normal direct-mode IIO device, and ext-info reads/writes are forwarded to the source channel.

## Risks

Scale math spans several IIO numeric formats and includes overflow-sensitive paths. Processed source channels cannot support raw availability. Invalid zero numerator/denominator properties are rejected, but extreme property values can still stress integer range and precision.

## Test/Build Signals

Build signal is `CONFIG_IIO_RESCALE` producing the platform driver and exported namespace symbols. Runtime signals include successful source-channel acquisition, correct derived scale/offset for each compatible, forwarded ext-info behavior, and raw read pass-through.
