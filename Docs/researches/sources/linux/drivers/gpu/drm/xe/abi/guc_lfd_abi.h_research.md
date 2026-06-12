# Research: sources/linux/drivers/gpu/drm/xe/abi/guc_lfd_abi.h

## Purpose
This header defines the GuC loadable firmware data file format used to package typed data blocks, including log event buffer data and operating-system information, alongside GuC license data.

## Important APIs/data structures
- `enum guc_lfd_type` names LFD block types, including log-events buffer, license, and OS info.
- `enum guc_lfd_os_type` defines OS identifiers.
- `struct guc_lfd_data`, `struct guc_lfd_data_log_events_buf`, and `struct guc_lfd_data_os_info` describe typed payload records.
- `struct guc_lfd_file_header` wraps the file with magic, version, header size, data size, and compatibility fields.
- Version and header masks include `GUC_LFD_FORMAT_VERSION_*`, `GUC_LFD_DATA_HEADER_MASK_*`, and `GUC_LFD_FILE_HEADER_VERSION_MASK_*`.

## Control flow
There is no runtime logic. Firmware packaging or loader code reads the file header, validates version and magic, then iterates typed data records and dispatches by `guc_lfd_type`.

## Dependencies
The header includes `<linux/types.h>` and `guc_lic_abi.h`, because one LFD data type embeds GuC license content.

## Integration points
It connects GuC firmware loading or metadata parsing with log-event configuration, license handling, and OS identification records consumed by firmware.

## Risks
File and record headers are ABI-visible binary layouts. Incorrect size accounting can skip records or read past the image. Version fields must be checked because newer data blocks can carry fields older loaders do not understand.

## Test/build signals
Compile coverage is loader code including the structures. Runtime signals are successful validation of LFD magic/version, correct iteration over typed records, and accepted license or log-event payloads.
