# Research: sources/linux/drivers/gpu/drm/imagination/pvr_rogue_riscv.h

## Purpose
This header defines Rogue RISC-V firmware address regions and helper macros for deriving firmware virtual region bases and address-remap control register offsets.

## Important APIs/Data Structures
- `ROGUE_RISCVFW_REGION_SIZE` and `ROGUE_RISCVFW_REGION_SHIFT` define 256 MiB region granularity.
- `enum rogue_riscvfw_region` assigns indices to SOCIF, bootloader data/code, shared cached/uncached data, core memory, and reserved slots.
- `ROGUE_RISCVFW_REGION_BASE(r)` computes a region base address.
- `ROGUE_RISCVFW_REGION_REMAP_CR(r)` computes the corresponding firmware core remap register offset.

## Control Flow
There is no runtime control flow. Firmware setup code uses the macros to address RISC-V firmware regions and remap registers.

## Dependencies
- `pvr_rogue_cr_defs.h` for `ROGUE_CR_FWCORE_ADDR_REMAP_CONFIG0`.
- Linux `bitops.h`, `sizes.h`, and `types.h` for bit helpers, `SZ_256M`, and fixed-width types.

## Integration Points
- RISC-V firmware initialization and remap programming code use these symbolic region names instead of hard-coded region numbers.
- The definitions parallel the MIPS firmware layout role but for newer Rogue RISC-V firmware processors.

## Risks
- Region numbering is firmware ABI; changing enum values changes address/remap semantics.
- The macro token-pastes region names, so callers must pass suffixes matching `ROGUE_RISCV_REGION_<name>`.
- Reserved slots document gaps but do not prevent misuse by callers.

## Test/Build Signals
- Build catches invalid macro names and missing register definitions.
- Runtime validation is through firmware boot and correct access to remapped firmware memory.
