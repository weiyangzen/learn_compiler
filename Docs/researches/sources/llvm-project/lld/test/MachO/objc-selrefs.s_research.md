# Research: sources/llvm-project/lld/test/MachO/objc-selrefs.s

## Purpose
Verifies explicit selector refs, ICF-driven deduplication, and selector refs synthesized from message sends. The file is a lit-style regression test for ObjC selector reference deduplication and implicit selector synthesis.

## Important APIs/Data Structures
`__TEXT,__objc_methname`, `__DATA,__objc_selrefs`, `_objc_msgSend`, `-no_fixup_chains`, ICF default behavior, and `llvm-otool -vs`. Source-local sections include `__TEXT,__objc_methname,cstring_literals`, `__DATA,__objc_selrefs,literal_pointers,no_dead_strip`. Source-local symbols/directives include `_objc_msgSend`.

## Control Flow
Split files create duplicate explicit selector refs and an object with message-send based implicit selectors; lld links explicit-only variants and mixed variants, then section dumps are checked.
The RUN pipeline has 17 command lines; it starts with `rm -rf %t; split-file %s %t` and finishes with `| FileCheck %s --check-prefix=EXPLICIT-AND-IMPLICIT`.

## Dependencies
Requires aarch64 plus `llvm-mc`, `%lld`, `llvm-otool`, and `FileCheck`.
Additional source-local dependency signals: constraints: REQUIRES: aarch64; tools: `llvm-mc`, `%lld`, `llvm-otool`, `FileCheck`; split-file members: `explicit-selrefs-1.s`, `explicit-selrefs-2.s`, `implicit-selrefs.s`.

## Integration Points
Connects ObjC selector literal sections, method-name string sections, ICF, and stub/message-send analysis.
It integrates with the LLVM lit test harness through `RUN:` substitutions and `FileCheck` expectations rather than through production code entry points in this file.

## Risks
lld intentionally differs from ld64 by deduping explicit selrefs only when ICF is enabled; regressions can change selector order, duplicate count, or fixup representation.
Because this is a regression test, the main maintenance risk is that broad linker layout or diagnostic changes can require carefully auditing expected output rather than mechanically updating checks.

## Test/Build Signals
Check prefixes assert the `__objc_selrefs` contents, including foo/bar duplicates or deduped forms and implicit `length`.
Additional signals: check prefixes: `EXPLICIT-AND-IMPLICIT`, `EXPLICIT-NO-ICF`, `EXPLICIT-WITH-ICF`; sample expected output: `REQUIRES: aarch64`; `RUN: rm -rf %t; split-file %s %t`; `RUN: llvm-mc -filetype=obj -triple=arm64-apple-darwin %t/explicit-selrefs-1.s -o %t/explic`.
