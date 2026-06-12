# Research: sources/linux/drivers/usb/gadget/function/storage_common.h

## Purpose
`storage_common.h` declares shared USB mass-storage gadget structures, constants, logging helpers, descriptor symbols, and LUN helper APIs. It is the common contract used by mass-storage function implementations.

## Important APIs/data structures
Important constants include SCSI command size, sense-code values, `INQUIRY_STRING_LEN`, `FSG_BUFLEN`, and `FSG_MAX_LUNS`. `struct fsg_lun` models a logical unit with backing file, geometry, access flags, sense/unit-attention state, device object, names, and inquiry string. `struct fsg_buffhd` models a pipeline buffer and its IN/OUT USB requests. Enums describe buffer state, function state, and data direction. The header declares exported descriptor arrays and the `fsg_lun_*`, `fsg_show_*`, and `fsg_store_*` APIs.

## Control flow
The header has only inline helpers and declarations. Implementations use `fsg_lun_is_open()` and `fsg_lun_from_dev()` in their control paths, while command engines consume the buffer and state enums to coordinate bulk transport.

## Dependencies
It depends on Linux device, USB storage, SCSI, and unaligned-access headers. Includers must also be compatible with the logging macros, which use `pr_debug`, `pr_err`, `pr_warn`, and `pr_info`.

## Integration points
Mass-storage and related function drivers include this header to share LUN representation, SCSI sense constants, descriptor templates, and configfs/sysfs attribute helpers implemented in `storage_common.c`.

## Risks
`struct fsg_lun` is shared mutable state and requires external locking around backing-file changes. Sense-code constants and buffer-state values must remain compatible with command-processing code outside this file subset. Descriptor globals are shared templates, so bind code must patch them carefully for each function instance.

## Test/build signals
Compile-time signals are successful builds of all mass-storage users. Runtime signals are correct logical-unit attribute exposure, SCSI sense reporting, stable buffer state transitions, and descriptor assignment using the declared FS/HS/SS arrays.
