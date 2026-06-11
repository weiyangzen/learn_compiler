# Research: sources/llvm-project/clang/test/Preprocessor/print-header-json.c

Source group: `group-006028-27ec4e2ae61b`
Grouped report: `Docs/researches/groups/group-006028-27ec4e2ae61b_research.md`

## `sources/llvm-project/clang/test/Preprocessor/print-header-json.c`
Purpose: validates JSON header-dependency reporting and rejects unsupported option/environment combinations. It tests both cc1 flags and driver environment-variable plumbing.

Important symbols/configuration: key options are `-header-include-format=json`, `-header-include-filtering=only-direct-system` or `direct-per-file`, and `-header-include-file %t.txt`; environment analogs are `CC_PRINT_HEADERS_FORMAT`, `CC_PRINT_HEADERS_FILTERING`, and `CC_PRINT_HEADERS_FILE`. Expected outputs include a simple JSON object for direct system headers and a versioned dependency graph with `includes` and `imports`, including module imports under `-fmodules`.

Dependencies/integration role: touches preprocessor include tracking, driver env handling, filesystem output, and module import reporting. It is effectively an interface test for machine-readable dependency output.

Risks/study notes: intentionally checks many failure modes, so wording of diagnostics is part of the contract. The direct-per-file module case is the most integration-heavy because it shifts from textual includes to module imports.
