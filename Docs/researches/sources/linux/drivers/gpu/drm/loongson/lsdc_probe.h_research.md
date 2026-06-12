# Research: sources/linux/drivers/gpu/drm/loongson/lsdc_probe.h

## Purpose
Declares the Loongson CPU PRID helper.

## Important APIs/Data Structures
Exposes `loongson_cpu_get_prid(u8 *impl, u8 *rev)`.

## Control Flow
No executable control flow is present.

## Dependencies
Depends on integer type `u8` being available from includers.

## Integration Points
Used by debugfs code for chip/CPU identification output.

## Risks
The helper name suggests broader chip detection, but listed usage is diagnostic only.

## Test/Build Signals
Compile-time signal is debugfs linking to the helper. Runtime signal is `chips` debugfs output.
