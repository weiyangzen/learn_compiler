# Research: sources/llvm-project/clang/include/clang/Basic/OperatorKinds.def

Source group: `group-004792-9dcd89835d6b`
Grouped report: `Docs/researches/groups/group-004792-9dcd89835d6b_research.md`

## `sources/llvm-project/clang/include/clang/Basic/OperatorKinds.def`
- X-macro database of overloadable C++ operators and their properties.
- Important content:
  - `OVERLOADED_OPERATOR` entries encode spelling, token name, unary/binary legality, and member-only restriction.
  - `OVERLOADED_OPERATOR_MULTI` covers multi-token spellings like `new[]`, `delete[]`, `()`, `[]`, `?`.
  - Includes `co_await` with token `kw_co_await`.
- Dependencies/configuration:
  - Caller supplies the macros; default multi-token form falls back to token `unknown`.
- Integration role:
  - Drives generation of operator enums/tables used in parsing and overload resolution.
- Risks:
  - Property bits are semantic: wrong unary/binary/member-only flags would corrupt overload validation.
  - `Conditional` is included even though `?:` is not overloadable, because overload-resolution machinery still needs it.
- Study notes:
  - The file comment is unusually good and explains each macro parameter.
