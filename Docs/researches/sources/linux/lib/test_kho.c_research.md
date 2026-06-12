# Research: sources/linux/lib/test_kho.c

## Purpose
- Tests Kexec Handover (KHO) preservation and restore by allocating random folio data, preserving folios and metadata through KHO, publishing an FDT subtree, and verifying checksum integrity after retrieval.

## Important APIs/Data Structures
- `struct kho_test_state` tracks allocated folios, physical folio metadata, preserved vmalloc metadata, preserved FDT folio, and checksum.
- `kho_test_generate_data()` allocates random-order folios up to `max_mem` and computes a checksum.
- `kho_test_preserve_data()` records physical address plus order for each folio and calls KHO preserve helpers.
- `kho_test_prepare_fdt()` creates the `kho_test` FDT subtree with compatible string, magic, folio count, metadata pointer, and checksum.
- `kho_test_restore()` and `kho_test_restore_data()` validate the FDT and recompute data checksum from restored folios.

## Control Flow
- Module init exits successfully without work if KHO is disabled.
- If a prior `kho_test` subtree exists, init validates magic/compatibility and restores data integrity.
- If no subtree exists, init allocates random data, preserves metadata and folios, builds the FDT, and registers the subtree for handover.
- Module exit removes the subtree, unpreserves data, releases folios, and frees metadata.

## Dependencies
- Depends on KHO APIs, kexec handover ABI, libfdt, folio allocation, vmalloc preservation, random data generation, and checksum helpers.
- Uses module parameter `max_mem` to bound preserved data size.

## Integration Points
- Integrates with the KHO subsystem by adding and retrieving a named FDT subtree `kho_test`.
- Uses `kho_preserve_folio()`, `kho_restore_folio()`, `kho_preserve_vmalloc()`, and `kho_restore_vmalloc()` as the preservation contract under test.

## Risks
- The test stores folio order in low physical-address bits, relying on page alignment and order bounds.
- Partial preservation failure must unpreserve already preserved objects exactly once; cleanup paths are therefore important.
- Exit assumes saved state exists, so module lifetime should follow the expected save path when KHO is enabled.

## Test/Build Signals
- Build signal is successful compilation with KHO and libfdt support.
- Runtime pass signal is `KHO restore succeeded` after handover or successful initial preservation with no error return.
- Failure signals include FDT validation errors, checksum mismatch, and `KHO restore failed` log output.
