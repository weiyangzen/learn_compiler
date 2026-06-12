# Research: sources/linux/drivers/media/platform/qcom/iris/iris_hfi_gen2_packet.h

## Purpose
`iris_hfi_gen2_packet.h` defines the gen2 HFI envelope and buffer payload structures plus packet-builder prototypes. It is the shared contract between gen2 command construction and response validation/parsing.

## Important APIs/data structures
Key structs are `struct iris_hfi_header`, `struct iris_hfi_packet`, and `struct iris_hfi_buffer`. The header carries total size, session ID, header ID, and packet count. The packet carries type, flags, payload info, port, packet ID, and flexible payload. The buffer payload carries HFI buffer type, index, base address, offsets, sizes, timestamp, flags, and reserved fields. Prototypes cover color conversion, color-info packing, system packets, session command/property packets, IFPC, and power-collapse prep.

## Control flow
Command code builds one header containing one or more packets and writes `hdr->size` bytes to the command queue. Response code validates the same header/packet layout and casts buffer command payloads to `struct iris_hfi_buffer`.

## Dependencies
It includes `iris_hfi_gen2_defines.h` and forward-declares `struct iris_core`; other signatures also use `struct iris_inst`.

## Integration points
Gen2 command code is the primary writer. Gen2 response code uses these layouts to parse firmware packets. Buffer and color metadata fields integrate with `iris_buffer` and V4L2 format state.

## Risks
The structures are firmware ABI, including 64-bit address/timestamp fields and flexible-array payload layout. Misaligned payload sizes or wrong `payload_info` values cause response validation failures or firmware rejection.

## Test/build signals
Build catches prototype and struct-name drift. Runtime validation includes successful command queue writes, response parsing of multi-packet headers, buffer completion, color metadata handling, and power-collapse command acceptance.
