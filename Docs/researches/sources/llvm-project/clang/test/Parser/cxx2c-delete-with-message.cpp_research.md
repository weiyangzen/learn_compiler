# Research: sources/llvm-project/clang/test/Parser/cxx2c-delete-with-message.cpp

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/cxx2c-delete-with-message.cpp`
- Purpose: parser/diagnostic coverage for C++26 `= delete("message")`, including valid string-literal form, malformed operands, and compatibility/pedantic warnings in earlier modes.
- Key details: `S` and free functions exercise plain `= delete`, empty parens, non-literal expressions, and all special members; `getMsg()` proves only a string literal is accepted syntactically. `CWG2876` checks non-function declarators and standalone-declaration rules; `GH109311` checks feature-test macro gated formatting.
- Integration/risk/study notes: depends on `-verify` label sets (`expected`, `pre26`, `compat`) rather than runtime behavior. High-value study point is how parser disambiguates deleted definitions before semantic checks and preserves mode-specific extension warnings.
