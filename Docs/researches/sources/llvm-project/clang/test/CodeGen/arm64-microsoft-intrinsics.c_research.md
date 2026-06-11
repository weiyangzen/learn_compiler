# Research: sources/llvm-project/clang/test/CodeGen/arm64-microsoft-intrinsics.c

Source group: `group-005750-b4535251e69e`
Grouped report: `Docs/researches/groups/group-005750-b4535251e69e_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm64-microsoft-intrinsics.c`
Purpose: large Microsoft ARM64 intrinsic lowering test, with Windows/Darwin acceptance and Linux rejection for undeclared spellings. Important symbols include `_InterlockedAdd*`, `_ReadWriteBarrier`, `__mulh`, `__umulh`, `__break`, `__hlt`, `__getReg`, the `x18` read/write/add/inc helpers, the `_Copy*` bit-cast helpers, bit-count operations, and `__prefetch`; checks cover atomic orderings, LLVM register metadata, integer widening, and raw load/store expansion for x18-based helpers. Dependencies are MS-compatibility mode, target triple quirks, and LLVM intrinsics like `llvm.read_register`, `llvm.ctlz`, `llvm.ctpop`, `llvm.prefetch`, `llvm.aarch64.break/hlt`. Integration role: this file is the main proof that Clang’s Microsoft intrinsic surface maps onto portable IR on ARM64. Risk/study note: signatures vary by LP64 and Darwin special cases, and the x18 helpers intentionally emit unaligned accesses.
