# Research: sources/linux/drivers/media/platform/qcom/iris/iris_hfi_gen2_packet.c

## Purpose
`iris_hfi_gen2_packet.c` provides low-level gen2 packet builders and color metadata packers. It centralizes construction of `iris_hfi_header` and `iris_hfi_packet` envelopes used by gen2 command code.

## Important APIs/data structures
Exports include V4L2-to-HFI color conversion helpers, `iris_hfi_gen2_get_color_info()`, `iris_hfi_gen2_packet_sys_init()`, `iris_hfi_gen2_packet_image_version()`, `iris_hfi_gen2_packet_session_command()`, `iris_hfi_gen2_packet_session_property()`, `iris_hfi_gen2_packet_sys_interframe_powercollapse()`, and `iris_hfi_gen2_packet_sys_pc_prep()`. Internal helpers create headers and append packets while incrementing `core->header_id` and `core->packet_id`.

## Control flow
Color helpers map V4L2 colorspace, transfer, and matrix values into HFI enums and pack color-info bitfields. Header creation zeroes the header and sets size/session/header ID. Packet creation appends a packet at `hdr + hdr->size`, fills metadata and optional payload, increments packet count, and advances total size. System init emits init plus UBWC configuration packets. Other system/session helpers create single-packet get-property, command, property, IFPC, and power-collapse messages.

## Dependencies
It depends on `iris_hfi_common.h`, `iris_hfi_gen2.h`, `iris_hfi_gen2_packet.h`, gen2 defines, platform UBWC config, and `struct iris_inst_hfi_gen2`.

## Integration points
`iris_hfi_gen2_command.c` calls these builders before writing packets to shared queues. Response code expects packet/header IDs and payload formats generated here.

## Risks
No local bounds checking is performed while appending packets; callers must allocate enough packet buffer. Header and packet IDs monotonically increment in `core`, so wrapping or concurrency assumptions matter. Color bit packing must stay aligned with firmware and response unpacking.

## Test/build signals
Signals include valid gen2 system init packet size/count, firmware image-version response, session command/property acceptance, correct UBWC configuration programming, and colorspace round-tripping through source-change responses.
