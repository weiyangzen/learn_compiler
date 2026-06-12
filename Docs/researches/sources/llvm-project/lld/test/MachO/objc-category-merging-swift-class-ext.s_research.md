# Research: sources/llvm-project/lld/test/MachO/objc-category-merging-swift-class-ext.s

## Purpose
Checks that category merging can fold an `@objc` Swift class extension and protocol method metadata into the Swift class metadata without corrupting Swift-specific class records. The file is a lit-style regression test for ObjC category merging for Swift class extensions with protocols.

## Important APIs/Data Structures
`-objc_category_merging`, Swift-mangled class/function symbols, ObjC class ro/rw data, protocol lists, method lists, and `llvm-objdump --objc-meta-data`. Source-local sections include `__TEXT,__text,regular,pure_instructions`, `__TEXT,__objc_methname,cstring_literals`, `__DATA,__objc_selrefs,literal_pointers,no_dead_strip`, `__TEXT,__const`, `__DATA,__const`, `__TEXT,__swift5_entry,regular,no_dead_strip`, `__TEXT,__swift5_typeref`, `__TEXT,__swift5_fieldmd`, `__TEXT,__constg_swiftt`, `__DATA,__data`; plus 8 more source-local entries. Source-local symbols/directives include `_main`, `_$s11MyTestClassAAC14protocolMethodyyF`, `_$s11MyTestClassAACABycfC`, `_$s11MyTestClassAACABycfc`, `_$s11MyTestClassAACMa`, `_$s11MyTestClassAACfD`, `_$s11MyTestClassAAC15extensionMethodyyF`, `_$s11MyTestClassAACAA0A8ProtocolAAMc`, `_$s11MyTestClassAACAA0A8ProtocolAAWP`, `"_symbolic`; plus 13 more source-local entries.

## Control Flow
The single arm64 object is linked as a dylib with merging enabled, then objdump output is matched to ensure the Swift class remains marked as Swift, carries base methods and protocol methods, and no separate category metadata survives incorrectly.
The RUN pipeline has 4 command lines; it starts with `rm -rf %t; mkdir %t && cd %t` and finishes with `llvm-objdump --objc-meta-data --macho cat_swift.dylib | FileCheck %s --check-prefixes=CHECK-MERGE`.

## Dependencies
Requires aarch64 plus `llvm-mc`, `%lld`, `llvm-objdump`, and `FileCheck`.
Additional source-local dependency signals: constraints: REQUIRES: aarch64; tools: `llvm-mc`, `%lld`, `llvm-objdump`, `FileCheck`.

## Integration Points
Exercises the boundary between lld/MachO ObjC category merging and Swift-emitted ObjC-compatible metadata.
It integrates with the LLVM lit test harness through `RUN:` substitutions and `FileCheck` expectations rather than through production code entry points in this file.

## Risks
Swift metadata commonly uses addends and non-ObjC naming conventions; regressions can erase category names, misplace protocol methods, or break runtime discovery.
Because this is a regression test, the main maintenance risk is that broad linker layout or diagnostic changes can require carefully auditing expected output rather than mechanically updating checks.

## Test/Build Signals
The `CHECK-MERGE` prefix is the main build signal and inspects the `__objc_classlist` dump rather than just symbol presence.
Additional signals: check prefixes: `CHECK-MERGE`; sample expected output: `REQUIRES: aarch64`; `RUN: rm -rf %t; mkdir %t && cd %t`; `RUN: llvm-mc -filetype=obj -triple=arm64-apple-macos -o cat_swift.o %s`.
