# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb4/t4_chip_type.h

## Purpose
This header centralizes Chelsio T4-family chip version and revision encoding. It lets the driver derive a chip generation from PCI IDs or encoded enum values and branch cleanly for T4, T5, and T6 behavior.

## Important APIs/Data Structures
- `CHELSIO_PCI_ID_VER()` extracts the high PCI device-ID version nibble.
- `CHELSIO_T4`, `CHELSIO_T5`, and `CHELSIO_T6` define supported chip generations.
- `CHELSIO_CHIP_CODE(version, revision)` encodes a generation/revision tuple.
- `CHELSIO_CHIP_VERSION(code)` and `CHELSIO_CHIP_RELEASE(code)` extract the tuple fields.
- `enum chip_type` lists supported revisions: `T4_A1`, `T4_A2`, `T5_A0`, `T5_A1`, and `T6_A0`, plus first/last revision aliases.
- `is_t4()`, `is_t5()`, and `is_t6()` are inline generation predicates.

## Control Flow
There is no runtime control flow beyond inline predicate evaluation. Driver code passes an `enum chip_type` or encoded chip code to the macros, compares the extracted generation, and selects generation-specific register fields, firmware commands, queue sizing, doorbell behavior, checksum layout, or feature support.

## Dependencies
- This header is standalone and only depends on normal C preprocessor and enum semantics.
- It is consumed by multiple cxgb4 files through `cxgb4.h` or direct inclusion; `sge.c` and `smt.c` both branch on `CHELSIO_CHIP_VERSION()`/`is_t4()`.

## Integration Points
- PCI probing code can translate device IDs into chip-generation decisions with `CHELSIO_PCI_ID_VER()`.
- SGE code uses chip type to select T4 legacy doorbells versus T5+ BAR2 fields, T6 RX error vector handling, fetch-burst sizes, congestion thresholds, and LSO/checksum field variants.
- SMT code uses chip generation to choose the T4/T5 two-entry-row SMT write format or the T6 single-entry format.

## Risks
- The encoding reserves only four bits each for version and revision. New generations or larger revision values would require compatible updates.
- Callers often use comparisons such as `<= CHELSIO_T5`; adding a generation with incompatible behavior requires auditing all range comparisons.
- If PCI ID version extraction and `enum chip_type` encoding diverge, generation detection can silently choose wrong hardware paths.

## Test/Build Signals
- Compile-time consumers validate that all referenced chip enum values and helper macros are present.
- Unit-style checks can assert that `CHELSIO_CHIP_VERSION(T5_A1) == CHELSIO_T5`, `CHELSIO_CHIP_RELEASE(T5_A1) == 1`, and `is_t6(T6_A0)` is true.
- Practical runtime signals appear indirectly through chip-specific paths in SGE, SMT, firmware command setup, and register programming.
