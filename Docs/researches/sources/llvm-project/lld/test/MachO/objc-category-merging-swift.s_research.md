# Research: sources/llvm-project/lld/test/MachO/objc-category-merging-swift.s

## Purpose
Ensures category merging tolerates Swift-generated ObjC metadata, including addends, while preserving category names enough to avoid crashes or bad metadata. The file is a lit-style regression test for ObjC category merging for Swift-emitted metadata.

## Important APIs/Data Structures
`-objc_category_merging`, `-no_objc_relative_method_lists`, Swift-mangled symbols, ObjC class/category structures, `__objc_methname`, `__objc_const`, and `llvm-objdump --objc-meta-data`. Source-local sections include `__TEXT,__text,regular,pure_instructions`, `__TEXT,__objc_methname,cstring_literals`, `__DATA,__objc_selrefs,literal_pointers,no_dead_strip`, `__TEXT,__swift5_entry,regular,no_dead_strip`, `__DATA,__data`, `__TEXT,__cstring,cstring_literals`, `__DATA,__objc_const`, `__DATA,__objc_data`, `__TEXT,__const`, `__TEXT,__constg_swiftt`; plus 6 more source-local entries. Source-local symbols/directives include `_main`, `_$s11SimpleClassAAC04baseB14InstanceMethods5Int32VyF`, `_$s11SimpleClassAACABycfC`, `_$s11SimpleClassAACABycfc`, `_$s11SimpleClassAACMa`, `_$s11SimpleClassAACfD`, `_$s11SimpleClassAAC22categoryInstanceMethodSiyF`, `_OBJC_METACLASS_$__TtC11SimpleClass11SimpleClass`, `_$s11SimpleClassMXM`, `"_symbolic`; plus 8 more source-local entries.

## Control Flow
The test assembles Swift-like arm64 metadata, links it into a dylib with category merging and traditional method lists, and checks the merged ObjC metadata dump for the Swift class and category-derived methods.
The RUN pipeline has 4 command lines; it starts with `rm -rf %t; mkdir %t && cd %t` and finishes with `llvm-objdump --objc-meta-data --macho cat_swift.dylib | FileCheck %s --check-prefixes=CHECK-MERGE`.

## Dependencies
Requires aarch64 and uses `llvm-mc`, `%lld`, `llvm-objdump`, and `FileCheck`.
Additional source-local dependency signals: constraints: REQUIRES: aarch64; tools: `llvm-mc`, `%lld`, `llvm-objdump`, `FileCheck`.

## Integration Points
Targets lld ObjC metadata rewriting when the source is Swift rather than clang ObjC.
It integrates with the LLVM lit test harness through `RUN:` substitutions and `FileCheck` expectations rather than through production code entry points in this file.

## Risks
The sensitive path is relocation/addend interpretation in Swift metadata and category identity preservation during synthetic metadata construction.
Because this is a regression test, the main maintenance risk is that broad linker layout or diagnostic changes can require carefully auditing expected output rather than mechanically updating checks.

## Test/Build Signals
`CHECK-MERGE` on the objc metadata dump is the authoritative signal; successful linking alone is insufficient.
Additional signals: check prefixes: `CHECK-MERGE`; sample expected output: `REQUIRES: aarch64`; `RUN: rm -rf %t; mkdir %t && cd %t`; `RUN: llvm-mc -filetype=obj -triple=arm64-apple-macos -o cat_swift.o %s`.
