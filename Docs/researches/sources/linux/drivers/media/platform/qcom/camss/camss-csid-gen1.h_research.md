# Research: sources/linux/drivers/media/platform/qcom/camss/camss-csid-gen1.h

## Purpose

This header defines decode and plain-format constants for first-generation Qualcomm CAMSS CSID hardware.

## Important APIs/Data Structures

- Decode constants cover uncompressed 6/8/10/12/14-bit formats and DPCM variants.
- `PLAIN_FORMAT_PLAIN8` and `PLAIN_FORMAT_PLAIN16` identify the plain-packing modes available to gen1 CSID blocks.
- The header uses a conventional include guard `QC_MSM_CAMSS_CSID_GEN1_H`.

## Control Flow

- This file has no executable control flow. It provides symbolic values for version-specific CSID implementations.

## Dependencies

- It has no includes and no external type dependencies.
- It is consumed by CSID 4.1/4.7-style implementations and common format tables that need gen1 decode values.

## Integration Points

- `camss-csid.c` includes this header before defining gen1-compatible format tables.
- Version-specific CSID files use the constants when writing CID/RDI decode and plain format fields.

## Risks

- Numeric values must match hardware documentation; mistakes would make otherwise valid V4L2 media bus formats decode incorrectly.
- Gen1 lacks `PLAIN_FORMAT_PLAIN32`, so sharing gen2 code paths without care could program unsupported values.

## Test/Build Signals

- Build validation is mostly inclusion by CSID sources without missing constants.
- Runtime validation comes from correct RAW/YUV capture on gen1 CSID hardware and successful DPCM/uncompressed decode behavior where supported.
