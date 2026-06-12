# Research: sources/linux/drivers/gpu/drm/imagination/pvr_fw_startstop.h

## Purpose
`pvr_fw_startstop.h` declares the firmware processor start and stop entrypoints used by core firmware lifecycle code.

## Important APIs/data structures
The header forward-declares `struct pvr_device` and exposes `pvr_fw_start()` and `pvr_fw_stop()`.

## Control flow
`pvr_fw_init()` calls `pvr_fw_start()` after firmware objects, CCBs, and FWIF structures are ready. Error and teardown paths call `pvr_fw_stop()` to return the GPU to reset after idle polling.

## Dependencies
The header has no heavy dependencies and intentionally avoids including register or firmware definitions. The implementation supplies all feature and register handling.

## Integration points
This header is consumed by `pvr_fw.c`, keeping start/stop register sequencing separate from firmware image processing and object lifetime management.

## Risks
Callers must only use these functions when firmware memory and processor ops are initialized. `pvr_fw_stop()` can return timeout errors that teardown paths must treat as a potential hardware quiesce failure.

## Test/build signals
Build signals are simple prototype and linkage checks. Runtime signals include clean firmware start during probe and clean stop during error unwind and device removal.
