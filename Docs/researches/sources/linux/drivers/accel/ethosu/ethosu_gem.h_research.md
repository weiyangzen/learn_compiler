# Research: sources/linux/drivers/accel/ethosu/ethosu_gem.h

## Purpose
- Declares the Ethos-U GEM object wrapper and the metadata structure used to cache validated command-stream region information.

## Important APIs/Data Structures
- Validation metadata: `struct ethosu_validated_cmdstream_info`.
- BO wrapper: `struct ethosu_gem_object`.
- Conversion helper: `to_ethosu_bo()`.
- Exported APIs: `ethosu_gem_create_object()`, `ethosu_gem_create_with_handle()`, `ethosu_gem_cmdstream_create()`.

## Control Flow
- The header shapes later control flow by letting the command-stream validator attach `info` only to cmdstream BOs, while regular region BOs remain plain DMA GEM objects.

## Dependencies
- Includes `ethosu_device.h` and DRM GEM DMA helpers.
- Used by `ethosu_gem.c` and `ethosu_job.c`.

## Integration Points
- The `info` pointer is the handshake between BO creation-time validation and submit-time region-size or write-dependency checks.

## Risks
- Using a cmdstream BO as a data region BO is explicitly rejected later, so the distinction encoded here is part of the driver’s safety model.

## Test/Build Signals
- Build signals: consistent struct use between the GEM and job layers.
- Runtime signals: validated command-stream BOs carry metadata, while regular BOs do not.
