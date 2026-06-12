# Research: sources/llvm-project/lld/test/MachO/objc.s

## Purpose
Tests archive extraction for files containing ObjC symbols, ObjC categories, Swift metadata, Swift IR metadata, and wrong-arch members. The file is a lit-style regression test for `-ObjC` archive member loading heuristics.

## Important APIs/Data Structures
`-ObjC`, `llvm-ar`, Swift sections such as `__swift`/`__swift5_fieldmd`, ObjC category/list sections, `--section-headers`, and symbol-table checks. Source-local sections include `__DATA,has_objc_symbol`, `__DATA,__objc_catlist`, `__TEXT,__swift`, `__TEXT,__swift5_fieldmd`, `__DATA,foo`, `__DATA,bar`, `__DATA,no_objc`. Source-local symbols/directives include `_OBJC_CLASS_$_MyObject`, `_has_dup`, `$s7somelib4Blah_pMF`, `_main`.

## Control Flow
The test builds several archive members with and without ObjC/Swift indicators, links executables with `-ObjC` against two archives, and verifies which sections and symbols were loaded.
The RUN pipeline has 32 command lines; it starts with `rm -rf %t; split-file %s %t` and finishes with `-ObjC 2>&1 | FileCheck %s --check-prefix=DUP-ERROR`.

## Dependencies
Requires x86 and arm tools; uses `llvm-mc`, `llvm-as`, `llvm-ar`, `%lld`, `llvm-objdump`, and `FileCheck`.
Additional source-local dependency signals: constraints: REQUIRES: x86, arm; tools: `llvm-mc`, `llvm-as`, `llvm-ar`, `%lld`, `llvm-objdump`, `FileCheck`; split-file members: `has-objc-symbol.s`, `has-objc-category.s`, `has-objc-symbol-and-category.s`, `has-swift.s`, `has-swift-ir-loaded.ll`, `has-swift-ir-not-loaded.ll`, `has-swift-with-space-ir-loaded.ll`, `has-swift-proto.s`, plus 4 more.

## Integration Points
Covers lld archive scanning, ObjC category detection, Swift metadata detection, bitcode object handling, and architecture filtering.
It integrates with the LLVM lit test harness through `RUN:` substitutions and `FileCheck` expectations rather than through production code entry points in this file.

## Risks
False negatives break ObjC categories at runtime; false positives bloat links or load wrong-arch members.
Because this is a regression test, the main maintenance risk is that broad linker layout or diagnostic changes can require carefully auditing expected output rather than mechanically updating checks.

## Test/Build Signals
`OBJC` FileCheck prefixes on section headers and symbols show the expected members were extracted.
Additional signals: check prefixes: `DUP-ERROR`, `DUP-FROM-OBJC`, `NO-OBJC`, `OBJC`; sample expected output: `REQUIRES: x86, arm`; `RUN: rm -rf %t; split-file %s %t`; `RUN: llvm-mc -filetype=obj -triple=x86_64-apple-darwin %t/has-objc-symbol.s -o %t/has-objc`.
