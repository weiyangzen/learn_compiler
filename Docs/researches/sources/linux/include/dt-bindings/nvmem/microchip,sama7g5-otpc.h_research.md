# Research: sources/linux/include/dt-bindings/nvmem/microchip,sama7g5-otpc.h

## Purpose
Defines an OTPC packet-address helper for Microchip SAMA7G5 NVMEM bindings.

## Important APIs/Data Structures
The only public macro is `OTP_PKT(id)`, which multiplies a packet ID by 4 to satisfy the NVMEM provider stride.

## Control Flow
DTS cells use `OTP_PKT(n)` where an offset is required; preprocessing turns the packet number into a byte offset aligned to the provider stride.

## Dependencies
Self-contained; depends on the SAMA7G5 OTPC NVMEM layout and a registered NVMEM stride of 4.

## Integration Points
Integrated by SAMA7G5 NVMEM cell descriptions and consumers that read OTP packet data.

## Risks
The helper encodes packet IDs, not arbitrary byte offsets. Double-multiplying or passing a byte offset to `OTP_PKT` would point at the wrong OTP cell.

## Test/Build Signals
Signals include dtc preprocessing, NVMEM cell registration without stride errors, and consumers reading expected OTP calibration or identity data.
