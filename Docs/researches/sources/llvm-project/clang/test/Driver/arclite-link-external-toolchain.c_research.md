# Research: sources/llvm-project/clang/test/Driver/arclite-link-external-toolchain.c

Source group: `group-005804-93a01b56ec26`
Grouped report: `Docs/researches/groups/group-005804-93a01b56ec26_research.md`

## `sources/llvm-project/clang/test/Driver/arclite-link-external-toolchain.c`
Purpose: negative test for `-fobjc-link-runtime` when an external Xcode SDK lacks `libarclite_macosx.a`, ensuring the error suggests increasing the deployment target and still shows user libs like `-lfoo`. Integration role: driver diagnostics around ARC runtime discovery in SDK-backed link flows. Risk is file-path-dependent message text.
