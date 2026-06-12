# Research: sources/linux/include/linux/mmc/sdio_ids.h

## Purpose
This header is the SDIO device ID registry used by SDIO function drivers for class, vendor, and device matching.

## Important APIs/data structures
- Standard class macros identify common SDIO function interfaces such as UART, Bluetooth, GPS, camera, WLAN, ATA, and Bluetooth AMP.
- Vendor and device macros define known SDIO IDs for vendors including ST-Ericsson, Intel, TI, Atheros, Broadcom/Cypress, Marvell, MediaTek, Microchip, NXP, Realtek, Siano, and RSI.
- The values are intended for use in `struct sdio_device_id` tables with `SDIO_DEVICE()` or `SDIO_DEVICE_CLASS()` from `sdio_func.h`.

## Control flow
There is no executable control flow. During driver binding, the SDIO bus compares enumerated function class/vendor/device IDs against driver ID tables populated with these macros.

## Dependencies
The header is standalone and contains only macro definitions guarded by include guards.

## Integration points
SDIO function drivers include this file to avoid hard-coded numeric IDs. The matching macros in `sdio_func.h` and the device IDs parsed into `struct sdio_func` use these constants.

## Risks
Wrong numeric IDs prevent drivers from binding or cause them to bind to the wrong hardware. The list is manually maintained and sorted by vendor/device, so additions should preserve readability and avoid duplicate/conflicting names. Some vendor naming spans acquisitions, such as Broadcom/Cypress, which can make aliases easy to confuse.

## Test/build signals
Build SDIO drivers that reference these IDs. Runtime signals are driver auto-binding for supported cards and absence of unexpected binding for unsupported functions. New IDs should be validated against actual card CIS/function IDs.
