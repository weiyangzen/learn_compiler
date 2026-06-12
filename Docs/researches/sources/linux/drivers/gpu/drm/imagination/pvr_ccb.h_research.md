# Research: sources/linux/drivers/gpu/drm/imagination/pvr_ccb.h

## Purpose
This header defines the shared CCB structure and public firmware-command APIs for the PowerVR driver.

## Important APIs/data structures
`struct pvr_ccb` stores firmware object handles, firmware virtual addresses, command count/size, a mutex, and CPU mappings for the control block and CCB storage. The API covers KCCB/FWCCB initialization and cleanup, FWCCB processing, KCCB command send variants, slot reservation/release, command completion waits, idleness checks, waiter wakeups, and KCCB fence allocation/release.

## Control flow
Users initialize CCBs during device/firmware setup, reserve or synchronously acquire KCCB slots before writing commands, wait for completions where needed, and clean up during device teardown.

## Dependencies
It includes `pvr_rogue_fwif.h`, Linux mutex/types, and uses `struct dma_fence` from included context. It forward-declares `pvr_device` and `pvr_fw_object`.

## Integration points
The header is consumed by device, firmware, queue, CCCB, and job code that communicates with firmware.

## Risks
The structure exposes raw CPU mappings and documents that locks are required for control/CCB access. Misuse can corrupt firmware-visible ring state.

## Test/build signals
Build success ensures all firmware communication users agree on the API. Runtime signals are clean KCCB/FWCCB setup, command submission, completion, and teardown.
