# Research: sources/llvm-project/clang/unittests/Format/FormatTestBase.h

Source group: `group-006119-9ce67d254c29`
Grouped report: `Docs/researches/groups/group-006119-9ce67d254c29_research.md`

## `sources/llvm-project/clang/unittests/Format/FormatTestBase.h`

Purpose: shared `gtest` fixture for clang-format unit tests. It centralizes formatting execution, expected-status checks, replacement application, and stability/idempotence assertions so language-specific test files only describe inputs and expected outputs.

Important symbols/configuration:
- `FormatTestBase : testing::Test`: core fixture.
- `StatusCheck`: `SC_ExpectComplete`, `SC_ExpectIncomplete`, `SC_DoNotCheck`; controls assertions on `FormattingAttemptStatus::FormatComplete`.
- `getDefaultStyle()`: defaults to `getLLVMStyle()`, intended for subclass override.
- `format(...)`: runs `reformat`, defaults to whole-file range if none supplied, records `ReplacementCount`, applies `tooling::Replacements`, and asserts success.
- `get*StyleWithColumns(...)`: convenience wrappers for style+column-limit permutations.
- `_verifyFormat(...)`: main oracle. Checks formatted output equals expected, expected text is stable when reformatted again, and for C++ also rechecks under `LK_ObjC` because Objective-C++ is treated as a superset path.
- `_verifyIncompleteFormat`, `_verifyIndependentOfContext`, `_verifyNoChange`, `verifyNoCrash`: targeted helpers.
- Macros `verifyFormat`, `verifyNoChange`, etc. inject `__FILE__`/`__LINE__` into `ScopedTrace` for better failure localization.

Dependencies:
- `FormatTestUtils.h` for `test::messUp`.
- `clang/Format/Format.h` for `FormatStyle`, `reformat`, status types.
- LLVM support/debug APIs and `gtest`.
- `tooling::Range`, `tooling::Replacements`, `applyAllReplacements`.

Integration role:
- This is the test harness layer beneath all formatting tests in this subset. It defines how tests interact with the formatter, how partial-range formatting is modeled, and what invariants every formatter test must satisfy.

Risks:
- `format()` synthesizes a full-file range using `{1, tooling::Range(0, Code.size())}` when `Ranges` is empty; this idiom is compact but easy to misread during maintenance.
- `_verifyFormat` only performs the Objective-C compatibility pass when `Language == LK_Cpp`; language-specific edge cases outside that branch are not cross-validated here.
- Stability checks depend on `messUp()` behavior from another file not shown here; fuzziness/coverage of “messed up” input is external.

Study notes:
- Read this first when interpreting any `verifyFormat(...)` test: it defines what “passing” means.
- `ReplacementCount` is exposed for tests that care how many edits were produced, though no use is shown in this prompt.
- `verifyNoCrash` deliberately skips completeness assertions, making it the right probe for reduced crashers and parser-fragment inputs.
