# Research: sources/llvm-project/clang/test/CodeGen/ptrauth-function-attributes.c

Source group: `group-005773-2c105d421b7d`
Grouped report: `Docs/researches/groups/group-005773-2c105d421b7d_research.md`

## `sources/llvm-project/clang/test/CodeGen/ptrauth-function-attributes.c`
Purpose: validates command-line pointer-authentication feature flags (`-fptrauth-calls`, `-fptrauth-returns`, `-fptrauth-auth-traps`, `-fptrauth-indirect-gotos`, jump-table hardening) becoming LLVM function attributes. Important symbol is `test`; dependencies are AArch64/iOS/Linux targets and feature flags. Integration role: option-to-IR-attribute plumbing for ptrauth/hardening features; risk is low but option-policy specific.
