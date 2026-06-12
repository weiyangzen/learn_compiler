# Research: sources/linux/drivers/scsi/qla2xxx/qla_dsd.h

## Purpose

`qla_dsd.h` defines compact data segment descriptor helpers used by the QLogic Fibre Channel driver when building firmware IOCBs from Linux scatter-gather entries. It abstracts the two descriptor formats the firmware consumes: 32-bit address/length descriptors and packed 64-bit address/length descriptors.

## Important APIs/Data Structures

- `struct dsd32`: 8-byte descriptor with little-endian 32-bit DMA address and length fields.
- `append_dsd32(struct dsd32 **dsd, struct scatterlist *sg)`: writes `sg_dma_address()` and `sg_dma_len()` into the current descriptor with unaligned little-endian stores, then advances the descriptor pointer.
- `struct dsd64`: packed 12-byte descriptor with little-endian 64-bit DMA address and 32-bit length.
- `append_dsd64(struct dsd64 **dsd, struct scatterlist *sg)`: same pointer-append contract for 64-bit descriptors.

## Control Flow

The header has no runtime control flow beyond the inline append helpers. Callers pass a pointer-to-current-descriptor and one mapped `scatterlist` element. The helper serializes the DMA address and length into firmware byte order and increments `*dsd`, allowing callers to loop over SG entries without duplicating pointer arithmetic.

## Dependencies

This header depends on Linux scatter-gather DMA accessors and `linux/unaligned.h`. It is included by `qla_fw.h`, whose IOCB structures embed `struct dsd64` fields for FCP command, CT, ELS, and other pass-through requests.

## Integration Points

The descriptor definitions are firmware ABI building blocks. `qla_fw.h` embeds them in request structures such as `cmd_type_6`, `cmd_type_7`, `cmd_bidir`, and `ct_entry_24xx`; implementation files then populate those descriptors while holding queue locks and after DMA mapping SCSI buffers.

## Risks

Because these helpers directly encode DMA addresses, they assume the scatterlist has already been DMA-mapped and that the firmware format matches the descriptor width. `append_dsd32()` truncates to 32 bits, so callers must not use it for addresses outside the device's 32-bit DMA capability. The 64-bit descriptor is packed and uses unaligned stores, so replacing the helpers with direct assignment could introduce alignment or endianness regressions.

## Test/Build Signals

Build coverage comes from compiling qla2xxx users of `qla_fw.h` and any queue-build paths that instantiate DSDs. Runtime signals are successful SCSI/ELS/CT I/O with nontrivial scatterlists, absence of DMA mapping warnings, and firmware acceptance of IOCBs that contain continuation DSDs.
