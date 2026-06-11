# Research: sources/llvm-project/clang/test/CodeGen/AArch64/type-sizes.c

Source group: `group-005162-bafc4708abf9`
Grouped report: `Docs/researches/groups/group-005162-bafc4708abf9_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/type-sizes.c`
Purpose: verifies AArch64 big-endian data layout and C type sizes as reflected in emitted LLVM IR. It checks primitive, complex, boolean, wchar, and enum sizes.

Important symbols/configuration: the top-level FileCheck matches the exact target datalayout string for `aarch64_be-none-linux-gnu`. Each small function returns `sizeof(...)`, making IR constants easy to verify; `check_wchar_unsigned` confirms signedness of `__WCHAR_TYPE__`, and `foo` confirms enum size is 4.

Dependencies/integration: no special headers; depends on Clang target ABI configuration and LLVM datalayout emission. This is basic ABI regression coverage.

Risks/study notes: the comments explicitly note PCS latitude versus Linux choices for `long` and `wchar_t`, so the test is platform-specific, not architecture-abstract. Useful as a compact ABI baseline reference.
