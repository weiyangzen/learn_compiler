# Research: sources/linux/drivers/media/platform/ti/vpe/vpdma_priv.h

## Purpose

`vpdma_priv.h` contains the private VPDMA register map, hardware data-type values, channel-number constants, descriptor layouts, bit masks, and inline pack/unpack helpers used by `vpdma.c`. It is the low-level contract between the helper library and VPDMA descriptor/register hardware.

## Important APIs/Data Structures

- Register offsets cover top-level list submission/status, background color, setup, max-size registers, interrupt status/mask groups, performance counters, and VPE/VIP client CSTAT registers.
- Data-type constants encode YUV, RGB, and motion-vector hardware type values, including errata-informed byte-order mappings.
- Channel-number constants map VPE channels and overlapping VIP channels to raw VPDMA channel numbers.
- `struct vpdma_dtd` is the 8-word data transfer descriptor, with unions for inbound and outbound meanings.
- `struct vpdma_cfd` is the 4-word configuration descriptor for direct/indirect block or ADB payloads.
- `struct vpdma_ctd` is the 4-word control descriptor for sync, reload, IRQ, and channel-abort operations.
- Inline helpers such as `dtd_type_ctl_stride()`, `dtd_pkt_ctl()`, `dtd_desc_write_addr()`, `cfd_pkt_payload_len()`, and `ctd_type_source_ctl()` pack descriptor words.
- Getter helpers decode descriptor fields for debug dumping.

## Control Flow

- `vpdma.c` builds descriptors by filling the structs defined here and using the inline packers to set bitfields.
- Data descriptors describe memory/client transfer direction, format type, field, stride, start address, channel, crop/compose dimensions, and outbound write-back behavior.
- Configuration descriptors point VPDMA at scaler coefficient blocks or MMR address/data blocks.
- Control descriptors synchronize on input/output channel completion or abort channels during cleanup and recovery.
- Register field macros are used for VPDMA list submission, busy/ready checks, client line-mode and frame-start programming, max-size programming, and interrupt manipulation.

## Dependencies

- Basic kernel integer types and `BIT()` are expected through including source/header context.
- Descriptor users depend on `vpdma.h` for public enums and buffer/list objects, while this header supplies private hardware encodings.
- VPE/VIP source files indirectly depend on this header when they need descriptor type definitions such as `struct vpdma_dtd` or VPDMA register constants.

## Integration Points

- `vpdma.c` is the primary consumer and exports higher-level helpers built from these definitions.
- `vip.c` uses raw channel constants, max-size register constants, and descriptor getters for interlaced field tracking.
- `vpe.c` relies on the descriptor sizes and channel values through `vpdma.h` APIs and VPE/VPDMA register programming.
- Debug output in `vpdma.c` decodes descriptors with the getter helpers defined here.

## Risks

- Bitfield masks and shifts define the hardware ABI. A one-bit error changes DMA direction, channel number, data type, or descriptor size.
- Some channel numbers are shared between VPE and VIP, so comments and users must keep the overlap clear.
- `ctd_get_fid0_ctl()` masks with `CTD_FID2_MASK`; that works only if FID0 and FID2 masks remain identical.
- The ADB size alignment requirement is documented here but enforced by callers and `vpdma_add_cfd_adb()` warnings/BUGs.
- The descriptor structs depend on exact 32-bit word ordering. Reordering fields or changing types would break hardware parsing.

## Test/Build Signals

- Build signal: `vpdma.c` should compile with all pack/get helpers inlined and descriptor sizes matching `VPDMA_DTD_DESC_SIZE` and `VPDMA_CFD_CTD_DESC_SIZE`.
- Runtime signal: valid VPDMA transfers across input, output, config, sync, and abort descriptors confirm the struct layouts and bitfields.
- Debug signal: descriptor dumps should decode packet type, channel, direction, format, and dimensions matching the expected list contents.
- Regression signal: any change to data-type constants should be tested with representative YUV, RGB, raw, and motion-vector operations.
