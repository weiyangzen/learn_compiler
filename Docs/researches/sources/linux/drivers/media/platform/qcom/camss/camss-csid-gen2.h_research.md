# Research: sources/linux/drivers/media/platform/qcom/camss/camss-csid-gen2.h

## Purpose

This header defines decode, encode, and plain-format constants for second-generation Qualcomm CAMSS CSID hardware.

## Important APIs/Data Structures

- Decode constants include uncompressed 6/8/10/12/14/16/20-bit formats, DPCM variants, user-defined, and payload-only modes.
- Encode constants cover RAW 8/10/12/14/16-bit values used by the gen2 test-pattern generator.
- Plain-format constants include 8, 16, and 32-bit packing modes.

## Control Flow

- The file has no runtime control flow. It is a symbolic register-value header.

## Dependencies

- No includes are required.
- Consumed by `camss-csid-gen2.c` and other CSID implementations that share gen2-style register field values.

## Integration Points

- Common format tables in `camss-csid.c` use these decode constants for gen2 media bus format metadata.
- Gen2 stream and TPG programming uses payload-only and encode-format values from this header.

## Risks

- The comment block labels the file as gen1 in prose even though the include guard and constants are gen2; this is documentation drift.
- Wrong numeric constants would break decode/encode hardware programming while leaving V4L2 negotiation apparently valid.

## Test/Build Signals

- Build validates the constants through gen2 CSID compilation.
- Runtime validation is correct capture/testgen output across RAW and YUV formats, especially payload-only RDI mode and RAW test-pattern encode widths.
