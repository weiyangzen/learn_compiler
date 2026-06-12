# Research: sources/linux/drivers/staging/media/atomisp/pci/sh_css_firmware.h

## Purpose
`sh_css_firmware.h` declares the host-side firmware loading interface and shared global firmware descriptors for the CSS driver.

## Important APIs/Data Structures
The file defines `struct sh_css_fw_bi_file_h`, the userspace firmware-file header containing `version`, `binary_nr`, and `h_size`. It declares the globals `sh_css_sp_fw`, `sh_css_blob_info`, and `sh_css_num_binaries`, and APIs for version query/check, firmware load/unload, generic blob loading, and blob descriptor extraction.

## Control Flow
There is no implementation control flow. Callers are expected to check or load a firmware image with `sh_css_check_firmware_version()`/`sh_css_load_firmware()`, use global descriptors during CSS setup, and call `sh_css_unload_firmware()` during teardown.

## Dependencies
The header includes `<system_local.h>`, `<ia_css_err.h>`, and `<ia_css_acc_types.h>`. It forward-declares `struct device` and relies on `ia_css_ptr`, `struct ia_css_fw_info`, and `struct ia_css_blob_descr` from included firmware/CSS types.

## Integration Points
This header is included by firmware parsing code, MMU/SP code that reads `sh_css_sp_fw`, and binary/parameter code that needs ISP blob descriptors. The file header struct is part of the external firmware image contract.

## Risks
Because global firmware descriptors are declared here, users must observe load/unload lifetime ordering. Any change to `struct sh_css_fw_bi_file_h` would break the firmware-file ABI unless the loader and firmware packaging are updated together.

## Test/Build Signals
The main build signal is successful compilation of all code that consumes `ia_css_fw_info` and `ia_css_blob_descr`. Runtime signals come from firmware load/unload paths and version diagnostics in `sh_css_firmware.c`.
