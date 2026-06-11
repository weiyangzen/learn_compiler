# Research: sources/llvm-project/clang/test/CodeGen/AArch64/svepcs.c

Source group: `group-005162-bafc4708abf9`
Grouped report: `Docs/researches/groups/group-005162-bafc4708abf9_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/svepcs.c`
Purpose: tests the `aarch64_sve_pcs` calling convention attribute in both declarations and definitions. It also verifies diagnostics on an unsupported non-AArch64 target.

Important symbols/configuration: `f` and `h` are marked `__attribute__((aarch64_sve_pcs))`; `g` is a normal function calling `f`. FileCheck expects the IR calling convention `aarch64_sve_vector_pcs` on the declaration, the call site, and the attributed definition.

Dependencies/integration: depends only on Clang attribute parsing and LLVM IR calling-convention emission, with separate C and C++ mangling checks. The i686 `-verify` run ensures the attribute is warned about off-target rather than silently accepted.

Risks/study notes: this is ABI metadata coverage, not SVE instruction coverage. The interesting point is that unsupported-target diagnostics coexist with preserved codegen checks for AArch64.
