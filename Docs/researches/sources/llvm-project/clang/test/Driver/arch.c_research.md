# Research: sources/llvm-project/clang/test/Driver/arch.c

Source group: `group-005804-93a01b56ec26`
Grouped report: `Docs/researches/groups/group-005804-93a01b56ec26_research.md`

## `sources/llvm-project/clang/test/Driver/arch.c`
Purpose: simple LLVM IR triple check showing `armv7a-unknown-linux-gnueabi` canonicalizes to `armv7-...`, while `armv8a` remains `armv8a-...`. Integration role: tiny canonicalization regression test. Study note: this is backend-emitted IR triple behavior, not `-###` text.
