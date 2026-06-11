# Research: sources/llvm-project/clang/test/CodeGen/catch-implicit-integer-sign-changes.c

Source group: `group-005760-ee3a5b473ffb`
Grouped report: `Docs/researches/groups/group-005760-ee3a5b473ffb_research.md`

## `sources/llvm-project/clang/test/CodeGen/catch-implicit-integer-sign-changes.c`
- Purpose: primary positive regression file for ordinary implicit sign-changing scalar conversions, with exact IR checks for the sanitizer’s decision logic and handler wiring.
- Important symbols/configuration: `RUN:` lines cover unsanitized, recover, no-recover, and trap modes. Metadata globals like `@[[UNSIGNED_INT]]`, `@[[SIGNED_INT]]`, `@[[UNSIGNED_CHAR]]`, `@[[SIGNED_CHAR]]`, plus typedef spellings `@[[UINT32]]` and `@[[INT32]]`, verify user-facing type descriptors in emitted diagnostics metadata. Functions cover the canonical positive shapes plus `explicit_conversion_interference0/1`.
- Dependencies/integration role: depends on Clang CodeGen lowering of implicit conversions and UBSan runtime hooks. The file validates three core check forms: source-negative-only, destination-negative-only after truncation, and source-sign vs destination-sign comparison after truncation.
- Risks: many checks are exact-step IR matches, so optimizer or CodeGen refactors can create noisy failures even if semantics stay correct. The two “explicit conversion interference” tests only require that some sanitizer call remains, not the exact site or condition.
- Study notes: this file is the best map of the sanitizer’s core model. `unsigned int -> signed int`, `signed int -> unsigned int`, and similar cases become simple sign tests; `unsigned int -> signed char` tests the truncated destination sign; `signed int -> signed char` is the strongest case because it must compare source and truncated destination signs. The typedef section shows that canonical types do not erase the spelled type names used in metadata.
