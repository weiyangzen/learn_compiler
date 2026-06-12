# Research: sources/linux/drivers/crypto/intel/qat/qat_common/icp_qat_hw_51_comp_defs.h

## Purpose
Defines the full bitfield vocabulary for QAT 5.1 compression and decompression control registers, including newer Zstd-oriented and internal tuning fields absent from earlier hardware generations.

## Important APIs/data structures
Contains enums and macros for SOM control, bypass compression, DMM algorithm, token fusion, BMS/HBS, SCB reset, Zstd frame generation, CNV/ASB disable, speculative decoder controls, mini xcam, programmable block drop, search depth, format selection, and LZ4 checksum presence. Every field has a bit position, mask, enum, and default value.

## Control flow
No runtime logic is present. The definitions feed into the typed builders in `icp_qat_hw_51_comp.h` or can be used directly by lower-level code constructing custom CSR values.

## Dependencies
Depends on Linux `GENMASK()` via `linux/bits.h`.

## Integration points
Serves as the detailed companion to `icp_qat_hw_51_comp.h` and underlies configuration of 5.1 compression/decompression hardware for newer QAT devices.

## Risks
Some fields are marked internal-only, which means software must understand whether they are intended for general driver use or reserved tuning. The dense mix of externally meaningful and internal knobs makes accidental misuse more likely than in the older defs header.

## Test/build signals
Build signals are simple macro availability and compatibility with the builder header. Runtime signals are correct compression behavior across formats, especially Zstd-specific paths that depend on these newer fields.
