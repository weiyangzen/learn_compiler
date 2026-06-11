# Research: sources/llvm-project/llvm/include/llvm/Support/ErrorOr.h

Source group: `group-006233-90609669b769`
Grouped report: `Docs/researches/groups/group-006233-90609669b769_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/ErrorOr.h`
- Purpose: older sum type representing either `T` or `std::error_code`, with pointer-like access.
- Important symbols: `ErrorOr<T>`, reference-storage support via `std::reference_wrapper`, converting constructors, `getError()`, and `operator==(ErrorOr<T>, E)` for error enums/conditions.
- Dependencies/integration: pure `<system_error>`-based API with no checked-state machinery; `Error.h` provides `errorOrToExpected`/`expectedToErrorOr` bridges.
- Risks/study notes: unlike `Expected<T>`, failure is not mandatory-consume and value access on error is undefined behavior; choose `Expected<T>` for typed errors and stronger misuse detection.
