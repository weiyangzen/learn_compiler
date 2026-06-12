# Research: sources/linux/drivers/scsi/aic7xxx/cam.h

## Purpose
This header carries a small compatibility subset of CAM concepts used by the aic7xxx Linux driver. It maps CAM-style request statuses, async event codes, wildcard path selectors, and CCB data direction flags onto Linux types and DMA direction constants.

## Important APIs/data structures
`cam_status` enumerates request lifecycle and error states such as `CAM_REQ_INPROG`, `CAM_REQ_CMP`, `CAM_SEL_TIMEOUT`, `CAM_SCSI_STATUS_ERROR`, `CAM_DEV_QFRZN`, and `CAM_STATUS_MASK`. `ac_code` enumerates async notifications such as transfer negotiation, bus reset, found/lost device, inquiry changes, and path registration changes. `ccb_flags` maps CAM direction names to Linux `DMA_FROM_DEVICE`, `DMA_TO_DEVICE`, and `DMA_NONE`. Wildcard constants define all-ones bus, target, and LUN selectors.

## Control flow
There is no runtime control flow. The file is declarative and provides constants and enums that driver code uses in switch statements, status fields, and compatibility logic.

## Dependencies
The file includes `<linux/types.h>` and assumes Linux DMA direction constants are visible in the include chain. It depends on the aic7xxx driver using BSD/CAM naming conventions internally while compiling in the Linux kernel environment.

## Integration points
Driver code can use `cam_status` values to preserve behavior and terminology shared with FreeBSD-derived aic7xxx code. Direction flags integrate with Linux DMA mapping paths through the `DMA_*` constants. Async event codes provide a shared vocabulary for negotiation, reset, and device-presence notifications inside the driver.

## Risks
The enum values are positional except for `CAM_DEV_QFRZN` and `CAM_STATUS_MASK`; changing ordering would break any code that persists or masks statuses. `CAM_DEV_QFRZN` is a flag bit sharing the status field, so callers must mask with `CAM_STATUS_MASK` when comparing base statuses. The header is only a subset of CAM, so adding code that assumes full CAM semantics would be unsafe.

## Test/build signals
Build signals include successful compilation of aic7xxx code that refers to CAM status and direction names. Tests should validate status masking behavior, direction-to-DMA mapping, and any switch statements that distinguish frozen-queue flags from base completion statuses.
