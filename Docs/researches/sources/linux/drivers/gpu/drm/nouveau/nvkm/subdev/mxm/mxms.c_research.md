# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/mxm/mxms.c

## Purpose
Parses and validates MXM System Information Structure blobs and exposes iteration over MXMS descriptor records.

## Important APIs/Data Structures
Exports `mxms_version`, `mxms_headerlen`, `mxms_structlen`, `mxms_checksum`, `mxms_valid`, `mxms_foreach`, and `mxms_output_device`. Uses `struct mxms_odev` from `mxms.h`.

## Control Flow
Validation checks signature, supported version, and checksum. `mxms_foreach` walks descriptors after the fixed header, derives header length/record length/entry count by descriptor type, optionally dumps bytes at debug level, and invokes a callback for requested descriptor types. `mxms_output_device` decodes an output-device descriptor into typed fields.

## Dependencies
Depends on `mxms.h`, unaligned little-endian helpers via `ROM16`/`ROM32`, and `nvkm_debug` logging.

## Integration Points
Used by `base.c` to validate discovered MXMS data and by `nv50.c` to match MXMS output descriptors against DCB entries.

## Risks
The parser trusts structure length from the blob and uses raw pointer walking; malformed lengths could lead to bad reads if validation coverage is insufficient. Unknown descriptor types abort iteration.

## Test/Build Signals
Build signal is successful linkage with MXM base/NV50 files. Runtime signals include accepted versions 2.0, 2.1, and 3.0, checksum pass/fail logs, and callback coverage for output-device descriptors.
