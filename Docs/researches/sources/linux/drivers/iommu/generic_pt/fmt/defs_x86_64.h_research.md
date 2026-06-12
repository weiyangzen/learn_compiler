# Research: sources/linux/drivers/iommu/generic_pt/fmt/defs_x86_64.h

## Purpose
This header supplies the generic page-table type and attribute definitions for the x86_64 page-table format.

## Important APIs/Data Structures
It defines 64-bit `pt_vaddr_t` and `pt_oaddr_t`. `struct x86_64_pt_write_attrs` carries leaf/table descriptor bits and GFP allocation flags. `pt_write_attrs` aliases the format-specific structure into the generic contract.

## Control Flow
The file is purely declarative. It is included before `pt_defs.h` and `x86_64.h` during template expansion.

## Dependencies
It depends on `linux/generic_pt/common.h` and Linux integer types. Generic allocation code in `iommu_pt.h` depends on the presence of `gfp`, while format installation paths depend on `descriptor_bits`.

## Integration Points
`iommu_x86_64.c` instantiates the generic IOMMU implementation with this type contract. The x86_64 format fills descriptor bits from IOMMU protection flags and optional AMD encryption behavior.

## Risks
The generic code assumes these aliases are in scope early. Any type-width mismatch would affect sign-extension handling, top-level range calculation, software-bit handling, and hardware root export.

## Test/Build Signals
Successful `IOMMU_PT_X86_64` compilation and KUnit runs across 4- and 5-level sign-extended and non-sign-extended configurations validate this type contract.
