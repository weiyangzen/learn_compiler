# Research: sources/llvm-project/clang/include/clang/Basic/DiagnosticASTKinds.td

Source group: `group-004788-a46a4883299c`
Grouped report: `Docs/researches/groups/group-004788-a46a4883299c_research.md`

## `sources/llvm-project/clang/include/clang/Basic/DiagnosticASTKinds.td`
- Purpose: TableGen source for `AST` diagnostics, dominated by constant-evaluation notes plus AST/ODR/module-layout/ABI/inline-asm warnings and errors.
- Important symbols/config: top-level `let Component = "AST"`, scoped `CategoryName` blocks (`Inline Assembly Issue`, `VTable ABI Issue`), reusable `TextSubstitution`s like `access_kind*`, and many parameterized formatters via `%select`, `%plural`, `%enum_select`.
- Dependencies/integration: relies on Clang diagnostic TableGen classes/macros such as `Note`, `Warning`, `Error`, `InGroup`, `DefaultIgnore`, `DefaultError`, `ShowInSystemHeader`; feeds generated diagnostic IDs/messages consumed by AST/Sema/import/module code.
- Risks/study notes: message correctness is tightly coupled to argument ordering and enum values used by emitters; many diagnostics encode language-version conditions in text, so call sites must pass matching selector values or diagnostics become misleading.
