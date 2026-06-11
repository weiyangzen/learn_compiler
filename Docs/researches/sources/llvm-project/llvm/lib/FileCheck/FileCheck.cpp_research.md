# Research: sources/llvm-project/llvm/lib/FileCheck/FileCheck.cpp

Source group: `group-006340-c737be609342`
Grouped report: `Docs/researches/groups/group-006340-c737be609342_research.md`

## `sources/llvm-project/llvm/lib/FileCheck/FileCheck.cpp`
- Core FileCheck implementation: parses CHECK directives into `Pattern`/`FileCheckString` objects, builds regex/fixed-string matchers, manages string/numeric variables, and executes matching plus diagnostics.
- Numeric-expression subsystem is substantial here: `ExpressionFormat`, `exprAdd/Sub/Mul/Div/Max/Min`, AST evaluation (`NumericVariableUse`, `BinaryOperation`), format inference/conflict checking, and substitution rendering for both regex use and diagnostics.
- Pattern parsing supports literal text, `{{regex}}`, string vars `[[X]]` / `[[X:...]]`, numeric blocks `[[#...]]`, legacy `@LINE`, explicit numeric formats (`%u/%d/%x/%X`, precision, `#` alternate hex form), function calls (`add/div/max/min/mul/sub`), and backrefs for same-line string reuses. `BackrefLimit` is hardcoded to 20.
- Matching path splits between `FixedStr` fast path and regex path. Regex path performs late substitution, updates `@LINE`, captures string/numeric definitions into `FileCheckPatternContext`, and converts matched numeric text back via `ExpressionFormat::valueFromStringRepr`.
- Directive/file orchestration lives here too: prefix parsing (`FindCheckType`, `PrefixMatcher`, `FindFirstMatchingPrefix`), check-file loading with implicit `CHECK-NOT`, regioning by `CHECK-LABEL`, DAG/NOT handling, line relation checks (`NEXT`, `SAME`, `EMPTY`), prefix validation, command-line variable definitions, and canonicalization of whitespace/CRLF input.
- Risks/study notes: parsing and matching are tightly coupled through shared mutable context; undefined numeric vars are intentionally tolerated during parse then diagnosed later; `FindRegexVarEnd` calls `exit(1)` on malformed bracket nesting rather than returning an `Error`; numeric evaluation widens `APInt` repeatedly on overflow, so correctness depends on signed semantics and format consistency.
