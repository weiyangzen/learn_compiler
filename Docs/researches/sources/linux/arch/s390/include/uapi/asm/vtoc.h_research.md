# Research: sources/linux/arch/s390/include/uapi/asm/vtoc.h

## Purpose
This header exports the on-disk label and extent layouts used for DASD VTOC handling on s390. It is a data-format definition file for CDL/LDL/CMS labels and multiple DSCB formats.

## Important APIs/data structures
The header defines many packed disk-layout structs: address helpers (`vtoc_ttr`, `vtoc_cchhb`, `vtoc_cchh`, `vtoc_labeldate`), volume labels (`vtoc_volume_label_cdl`, `vtoc_volume_label_ldl`, `vtoc_cms_label`), extent descriptors (`vtoc_extent`, `vtoc_ds5ext`, `vtoc_ds7ext`), device constants (`vtoc_dev_const`), and DSCB-like records (`vtoc_format1_label`, `vtoc_format4_label`, `vtoc_format5_label`, `vtoc_format7_label`).

## Control flow
There is no executable logic. Higher-level DASD/VTOC code reads or writes on-disk sectors and overlays these packed structs to parse labels, locate extents, describe free space, and interpret dataset metadata.

## Dependencies
The only explicit dependency is `<linux/types.h>`. The real dependency surface is the IBM DASD/VTOC disk format specification that fixes field meaning and byte order.

## Integration points
It integrates with DASD tools, partition/layout utilities, filesystem setup code, and kernel DASD/VTOC parsers that need architecture-correct views of CKD/FBA label records.

## Risks
These are raw disk-layout structures, so packing is critical. Any compiler-induced padding would corrupt interpretation. Many fields are opaque character arrays or historic encoded values rather than typed substructures, so callers must know the disk-format rules externally.

## Test/build signals
There are no tests in the header. Build confidence is limited to inclusion and expected structure sizes. Runtime confidence depends on correct interoperability with actual DASD volume labels and VTOC records.
