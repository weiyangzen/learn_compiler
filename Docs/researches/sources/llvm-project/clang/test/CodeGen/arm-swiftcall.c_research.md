# Research: sources/llvm-project/clang/test/CodeGen/arm-swiftcall.c

Source group: `group-005748-98278b39ece2`
Grouped report: `Docs/researches/groups/group-005748-98278b39ece2_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-swiftcall.c`
- Purpose: broad ABI regression suite for ARM Swift calling conventions, covering parameter/result attributes, aggregate decomposition, union merging, vector legalization, and sret thresholds on Apple ARM triples.
- Important symbols/configuration: `RUN` uses multiple ARM Apple targets with `-no-enable-noundef-analysis`; macros define ABI attributes: `SWIFTCALL`, `SWIFTASYNCCALL`, `OUT`, `ERROR`, `CONTEXT`, `ASYNC_CONTEXT`; `TEST(TYPE)` auto-generates `return_TYPE`, `take_TYPE`, and `test_TYPE` wrappers.
- Dependencies and integration role: early tests validate parameter ABI markers such as `swiftself`, `swiftasync`, `swifterror`, and indirect results. The bulk of the file then checks how structs, unions, scalar aggregates, and ext-vector types are exploded into LLVM IR parameters/results or forced to indirect passing.
- Visible lowering patterns: small homogeneous or scalar-friendly aggregates return as scalars or tuples; large or layout-hostile types use `sret`/pointer passing; misaligned packed fields alter decomposition; large vectors like `int8`/`float8` are legalized into smaller IR pieces; unions are classified by merged storage shape, not source-field identity.
- Risks: extremely brittle by design. Any change to ARM Swift ABI lowering, alignment handling, vector legalizer policy, or tuple formation will trip detailed checks. One comment explicitly notes an open ABI question: `indirect_result_2` “maybe shouldn't suppress sret.”
- Study notes: treat the file as a catalog of classification rules. The generated `test_TYPE` functions are especially helpful because they show both return lowering and the re-expansion needed to pass the same value back into a `swiftcc` callee.
