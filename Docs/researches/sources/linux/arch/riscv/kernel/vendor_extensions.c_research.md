# Research: sources/linux/arch/riscv/kernel/vendor_extensions.c

## Purpose
Central registry for RISC-V vendor ISA extension tables. It exposes the enabled vendor extension lists compiled into the kernel and provides the common availability query used by other code paths.

## Important APIs/Data Structures
- `riscv_isa_vendor_ext_list[]`: global array of per-vendor extension descriptors, populated conditionally from Andes, MIPS, SiFive, and T-Head support objects.
- `riscv_isa_vendor_ext_list_size`: exported array size for iteration helpers.
- `__riscv_isa_vendor_extension_available(int cpu, unsigned long vendor, unsigned int bit)`: exported predicate that chooses the correct bitmap set and tests one vendor-extension bit.
- `struct riscv_isa_vendor_ext_data_list` and `struct riscv_isavendorinfo`: hold all-harts and per-hart bitmaps.

## Control Flow
- Build-time `#ifdef` gates decide which vendor list symbols are inserted into `riscv_isa_vendor_ext_list[]`.
- Availability checks switch on `vendor` to select the matching global/per-hart bitmap set.
- If `cpu != -1`, the function narrows from the all-harts bitmap to a specific hart bitmap.
- It rejects unknown vendors and out-of-range bits, then returns `test_bit()` on the selected bitmap.

## Dependencies
- Depends on vendor-specific descriptor objects declared in the listed vendor files.
- Includes `asm/vendorid_list.h` for vendor IDs and `asm/vendor_extensions.h` for shared types.
- Uses bit operations and `ARRAY_SIZE()` from generic kernel headers.

## Integration Points
- Acts as the shared front door for vendor-extension presence checks after per-vendor tables are populated.
- Exports `__riscv_isa_vendor_extension_available`, so other arch code can query vendor extension state without hard-coding vendor tables.

## Risks
- Switch coverage must stay aligned with the set of compiled vendor tables; adding a new vendor list without updating the switch would make lookups silently fail.
- `cpu` indexing assumes the per-hart bitmap arrays were sized and initialized consistently elsewhere.
- Invalid bit positions are rejected late; callers that pass wrong enum values get `false`, not a diagnostic.

## Test/Build Signals
- Presence in the build depends on the top-level arch code compiling vendor extension support.
- The exported symbol and conditional references make link errors likely if a configured vendor object is missing.
- No self-test logic exists here; correctness is mostly signaled by successful vendor table linkage and runtime query behavior.
