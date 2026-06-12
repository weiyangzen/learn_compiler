# Research: sources/linux/tools/testing/selftests/kvm/include/arm64/gic_v3.h

## Purpose
This header is the arm64 KVM selftest register map for GICv3/GICv4-related distributor, redistributor, ITS, LPI/VLPI, and CPU-interface fields. It gives tests symbolic offsets and bit masks instead of embedding raw constants.

## Important APIs/Data Structures
- Distributor offsets include `GICD_CTLR`, `GICD_TYPER`, pending/active/enable/priority/config arrays, ESPI ranges, and ID registers.
- Redistributor offsets and fields include `GICR_TYPER`, `GICR_WAKER`, LPI property/pending baser fields, SGI-base registers, and VLPI `VPROPBASER`/`VPENDBASER`.
- ITS definitions cover `GITS_*` registers, `GITS_TRANSLATER`, BASER/CBASER cacheability/shareability fields, command IDs, and expected ITS error codes.
- CPU-interface masks cover `ICC_CTLR_EL1`, priority mask, binary point, group enable, SRE, SGI routing, and selected GICH/ICH fields.

## Control Flow
The file contains only macros. Some macros compute derived values such as number of SPIs, ID bits, ESPI count, redistributor PPI count, BASER entry sizes, address extraction, and 52-bit physical address packing.

## Dependencies
The header relies on bit macros such as `GENMASK`, `GENMASK_ULL`, and `BIT_ULL` being available through the surrounding selftest include environment. It is included by GIC/VGIC tests and guest helper implementations.

## Integration Points
VGIC init tests use distributor and redistributor offsets such as `GICD_TYPER2` and `GICR_TYPER`. IRQ tests use CPU-interface masks and interrupt state offsets indirectly through GIC helpers. ITS/LPI tests use `GITS_TRANSLATER`, LPI property bits, and ITS command constants.

## Risks
As a constants header, correctness depends on staying synchronized with GIC architecture and KVM emulation behavior. Misdefined offsets can silently make tests read or write the wrong emulated register. Some definitions cover GICv4/VLPI paths even when specific tests only use a subset.

## Test/Build Signals
There is no standalone executable. Build coverage comes from every arm64 GIC/VGIC selftest that includes the header; runtime coverage is strongest in `vgic_init.c`, `vgic_irq.c`, and `vgic_lpi_stress.c`.
