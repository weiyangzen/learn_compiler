# Research: sources/linux/include/linux/mtd/jedec.h

## Purpose
Defines the packed JEDEC NAND parameter page format and related feature/optional-command bits.

## Important APIs/data structures
`struct jedec_ecc_info` stores ECC strength, codeword size, bad blocks per LUN, and endurance. `struct nand_jedec_params` is the packed JESD parameter page, covering revision/features, manufacturer/model IDs, memory organization, electrical timings, ECC/endurance, vendor fields, and CRC. Constants define 16-bit bus support and read-cache optional command support.

Local declaration scan: 3 macros, 3 struct declarations, 0 enum declarations. Notable declarations include structs `jedec_ecc_info`, `nand_jedec_params`, `jedec_ecc_info`.

## Control flow
Raw NAND identification code reads the JEDEC parameter page, validates signature/CRC externally, then decodes little-endian geometry, feature, timing, and ECC fields from this packed layout.

## Dependencies
Relies on kernel fixed-width types, little-endian integer annotations, `BIT()`, and `__packed` from surrounding kernel headers. Direct include scan: none.

## Integration points
Included by raw NAND support to supplement ONFI or ID-byte detection when a chip advertises JEDEC parameter information.

## Risks
The structs are wire-format ABI and must remain packed. Consumers must convert little-endian fields before arithmetic and must handle absent or vendor-specific reserved data.

## Test/build signals
Build signals come from raw NAND detection code. Runtime signals include successful JEDEC signature detection, CRC validation, and geometry/ECC values matching chip datasheets.
