# Research: sources/linux/drivers/media/platform/qcom/camss/camss-csid-gen3.h

## Purpose

This header defines decode and plain-format constants for third-generation Qualcomm CAMSS CSID hardware.

## Important APIs/Data Structures

- Decode constants include uncompressed 8/10/12/14/16/20/24-bit values and payload-only mode.
- Plain-format constants cover 8, 16, and 32-bit packing.
- The include guard is `__QC_MSM_CAMSS_CSID_GEN3_H__`.

## Control Flow

- This is a constant-only header and has no executable control flow.

## Dependencies

- No includes are required.
- Consumed by `camss-csid-gen3.c` and potentially format tables that need gen3 register field values.

## Integration Points

- `camss-csid-gen3.c` uses `DECODE_FORMAT_PAYLOAD_ONLY` for RDI stream configuration.
- Common CSID format negotiation remains in `camss-csid.c`; this header supplies register values used after negotiation.

## Risks

- Gen3 supports a different subset than gen2: no 6-bit or DPCM decode constants are defined here.
- Numeric mismatch would corrupt RDI decode programming even if media bus format negotiation succeeds.

## Test/Build Signals

- Build signal is successful inclusion by gen3 CSID implementation.
- Runtime signal is correct RAW/YUV payload forwarding on gen3 hardware, especially when RDI is configured for payload-only mode.
