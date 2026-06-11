# Research: sources/llvm-project/clang/test/Preprocessor/ptrauth_feature.c

Source group: `group-006028-27ec4e2ae61b`
Grouped report: `Docs/researches/groups/group-006028-27ec4e2ae61b_research.md`

## `sources/llvm-project/clang/test/Preprocessor/ptrauth_feature.c`
Purpose: matrix test for individual pointer-authentication feature macros exposed through `__has_feature` and `__PTRAUTH__`. It checks one flag at a time and names the expected enabled/disabled feature branch in output.

Important symbols/configuration: features covered include `ptrauth_calls`, `ptrauth_returns`, vtable pointer address/type discrimination, type-info vtable discrimination, function pointer type discrimination, init/fini, init/fini address discrimination, indirect gotos, ELF GOT, and Objective-C signable class. Each `RUN:` line passes one `-fptrauth-*` flag and pairs `CHECK` prefixes like `CALLS`, `RETS`, `VPTR_ADDR_DISCR`, `ELFGOT`, or their negative counterparts.

Dependencies/integration role: this is the granular contract test for Clang’s pointer-auth feature-detection API. It ensures source-level conditional compilation matches the corresponding frontend switches, even when some flags are only meaningful in combination for codegen.

Risks/study notes: the opening comment is the key caveat: preprocessor features mirror driver flags exactly, not effective codegen semantics. That makes this file a feature-plumbing test, not a validation of runtime usefulness.
