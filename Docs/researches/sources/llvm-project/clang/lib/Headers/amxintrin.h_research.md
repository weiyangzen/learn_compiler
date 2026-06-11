# Research: sources/llvm-project/clang/lib/Headers/amxintrin.h

Source group: `group-004923-a439862836f4`
Grouped report: `Docs/researches/groups/group-004923-a439862836f4_research.md`

## `sources/llvm-project/clang/lib/Headers/amxintrin.h`
- Purpose: foundational Intel AMX header defining tile types, tile configuration/load/store/zero, and base INT8/BF16 tile dot-product APIs.
- Symbols/configuration: enabled via `<immintrin.h>` on `__x86_64__`; defines target-specific attribute bundles for `"amx-tile"`, `"amx-int8"`, and `"amx-bf16"`; introduces `_tile1024i` vector storage type and structured `__tile1024i { row, col, tile; }`.
- Dependencies/integration: this is the central integration point that later AMX headers build on; it exposes both raw macro intrinsics on compiler tile operands and typed wrappers that preserve row/column metadata for codegen.
- Risks/study notes: `row` and `col` are `const unsigned short`, signaling that compile-time-known shape is preferred; every typed wrapper derives hardware instruction shape from those fields, so stale or mismatched metadata would silently miscompile at the interface level.
