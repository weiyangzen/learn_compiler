# Research: sources/llvm-project/clang/test/Preprocessor/init-v7k-compat.c

Source group: `group-006025-df2e8bf0c7ca`
Grouped report: `Docs/researches/groups/group-006025-df2e8bf0c7ca_research.md`

## `sources/llvm-project/clang/test/Preprocessor/init-v7k-compat.c`
- Purpose: compatibility test asserting that `arm64_32-apple-ios7.0` and `thumbv7k-apple-watchos2.0` expose the same core ABI-relevant predefined macros.
- Important symbols/configuration: checks absence of `_LP64` and big-endian markers; confirms 32-bit pointer/`long` model via `__POINTER_WIDTH__`, `__SIZEOF_POINTER__`, `__SIZEOF_LONG__`, `__INTPTR_TYPE__`, `__SIZE_TYPE__`; validates standard integer/float limits and Darwin-specific `__USER_LABEL_PREFIX__ _`.
- Dependencies: `%clang_cc1 -E -dM -ffreestanding` with two different Apple triples, both matched through a single `CHECK` prefix.
- Integration role: guards source compatibility for headers/runtime code shared between watchOS `thumbv7k` and `arm64_32` by pinning their common macro surface.
- Risks: because both triples share one expectation set, intentional divergence would require restructuring the test; it only verifies common ABI-facing macros, not architecture-specific ones.
- Study notes: the main takeaway is that `arm64_32` is intentionally treated like a 32-bit C data model despite being ARM64-family.
