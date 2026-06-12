# Research: sources/linux/drivers/dma/ioat/hw.h

## Purpose
`hw.h` defines the IOAT hardware descriptor formats and hardware identity constants. It is the authoritative description of what the driver writes into descriptor rings for memcpy, XOR, PQ, and RAID16 operations.

## Important APIs/Data Structures
- PCI device ID constants identify supported Intel IOAT generations such as IVB, HSW, BWD, BDX, SKX, and ICX.
- Version constants (`IOAT_VER_1_2` through `IOAT_VER_3_4`) are used to gate feature handling and workarounds.
- `struct ioat_dma_descriptor` is the base copy/null descriptor with bitfields for interrupt, completion writeback, fence, null, and opcode.
- `struct ioat_xor_descriptor` and `struct ioat_xor_ext_descriptor` describe XOR and XOR-validate operations, including extended source address storage.
- `struct ioat_pq_descriptor`, `ioat_pq_ext_descriptor`, and `ioat_pq_update_descriptor` model RAID P/Q generation and validation, including coefficients and writeback error bits.
- `struct ioat_pq16a_descriptor`, `ioat_pq16b_descriptor`, and `struct ioat_sed_raw_descriptor` support extended 16-source PQ through super-extended descriptors.

## Control Flow
- The file is declarative, but prep code depends on these layouts to decide which union view of `struct ioat_ring_ent` to use and how many chained descriptors are required.
- Completion/error handling inspects fields such as PQ validation writeback bits and opcodes defined here to classify results.

## Dependencies
- Uses standard integer types only; it is consumed through `dma.h` and directly by the IOAT source files.
- Closely coupled with `prep.c`, which writes these formats, and `dma.c`, which decodes some of their fields on cleanup/error.

## Integration Points
- Descriptor unions in `dma.h` point directly at these structures.
- Opcode constants are the shared vocabulary between the submit path and the cleanup/error path.
- Device ID and version constants are referenced from probe-time chipset detection in `init.c`.

## Risks
- Bitfield layout must match hardware exactly; accidental reordering or type changes would silently corrupt DMA programming.
- The file mixes several descriptor generations in one namespace, so callers must choose the correct layout based on capability/version.
- RAID16 support depends on correctly matching SED size and source-address placement across multiple structures.

## Test/Build Signals
- Build-time confidence comes from successful compilation of IOAT prep and cleanup code against these structures.
- Runtime confidence comes from the IOAT self-tests and from successful descriptor execution without channel errors.
