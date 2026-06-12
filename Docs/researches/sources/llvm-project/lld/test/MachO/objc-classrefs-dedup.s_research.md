# Research: sources/llvm-project/lld/test/MachO/objc-classrefs-dedup.s

## Purpose
Verifies that identical `__objc_classrefs` entries are coalesced when ICF is enabled while keeping correct runtime-bound and locally-defined class references. The file is a lit-style regression test for Deduplication of ObjC class reference literals.

## Important APIs/Data Structures
`--icf=all`, `__DATA,__objc_classrefs`, `_OBJC_CLASS_$_Foo`, `_OBJC_CLASS_$_Bar`, `_OBJC_CLASS_$_Baz`, and `llvm-otool -o`. Source-local sections include `__DATA,__objc_data`, `__DATA,__objc_classrefs`. Source-local symbols/directives include `_OBJC_CLASS_$_Foo`, `_OBJC_CLASS_$_Bar`, `_OBJC_CLASS_$_Baz`.

## Control Flow
Split assembly creates a defining dylib for Foo/Bar and object files with duplicate references plus a local Baz class; lld links them with ICF, then otool checks the classrefs section contains exactly three unique entries.
The RUN pipeline has 7 command lines; it starts with `rm -rf %t; split-file %s %t` and finishes with `llvm-otool -o %t/out | FileCheck %s`.

## Dependencies
Requires x86 and depends on `llvm-mc`, `%lld`, `llvm-otool`, and `FileCheck`.
Additional source-local dependency signals: constraints: REQUIRES: x86; tools: `llvm-mc`, `%lld`, `llvm-otool`, `FileCheck`; split-file members: `defs.s`, `refs1.s`, `refs2.s`.

## Integration Points
Connects ICF/literal deduplication with ObjC runtime metadata and dynamic binding.
It integrates with the LLVM lit test harness through `RUN:` substitutions and `FileCheck` expectations rather than through production code entry points in this file.

## Risks
Over-deduplication can conflate local and external class references; under-deduplication regresses section size and expected metadata canonicalization.
Because this is a regression test, the main maintenance risk is that broad linker layout or diagnostic changes can require carefully auditing expected output rather than mechanically updating checks.

## Test/Build Signals
The checked `__objc_classrefs` section lists Foo and Bar as zero-valued runtime binds and Baz as a local address.
Additional signals: sample expected output: `REQUIRES: x86`; `RUN: rm -rf %t; split-file %s %t`; `RUN: llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/defs.s -o %t/defs.o`.
