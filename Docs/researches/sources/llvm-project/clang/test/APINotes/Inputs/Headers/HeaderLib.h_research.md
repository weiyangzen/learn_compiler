# Research: sources/llvm-project/clang/test/APINotes/Inputs/Headers/HeaderLib.h

Source group: `group-005010-3feb20662402`
Grouped report: `Docs/researches/groups/group-005010-3feb20662402_research.md`

## `sources/llvm-project/clang/test/APINotes/Inputs/Headers/HeaderLib.h`
- Purpose: broad header fixture for nullability and unavailability notes on functions, globals, typedefs, and structs.
- Important symbols: `custom_realloc`, `global_int`, `unavailable_function`, `do_something_with_pointers`, `do_something_with_arrays`, `take_pointer_and_int`, unavailable typedef/struct names.
- Dependencies/integration: consumed by `nullability.c` and likely other APINotes tests.
- Risks/study notes: array parameters and pointer globals are good study targets for how APINotes rewrite types/diagnostics.
