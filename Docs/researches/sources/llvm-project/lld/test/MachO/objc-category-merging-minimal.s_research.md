# Research: sources/llvm-project/lld/test/MachO/objc-category-merging-minimal.s

## Purpose
Validates `-objc_category_merging` on arm64 by comparing unmerged categories, categories merged into one synthetic category, and categories merged into a base class. The file is a lit-style regression test for Objective-C category merging for ordinary ObjC metadata.

## Important APIs/Data Structures
`-objc_category_merging`, `-no_objc_relative_method_lists`, `llvm-objdump --objc-meta-data`, ObjC class/category metadata sections such as `__objc_catlist`, `__objc_classlist`, `__objc_const`, `__objc_methname`, and `__objc_imageinfo`. Source-local sections include `__DATA,__objc_data`, `__TEXT,__text,regular,pure_instructions`, `__TEXT,__objc_classname,cstring_literals`, `__TEXT,__objc_methname,cstring_literals`, `__TEXT,__objc_methtype,cstring_literals`, `__DATA,__objc_const`, `__DATA,__objc_catlist,regular,no_dead_strip`, `__DATA,__objc_imageinfo,regular,no_dead_strip`, `__DATA,__objc_classlist,regular,no_dead_strip`, `__TEXT,__cstring,cstring_literals`. Source-local symbols/directives include `_OBJC_CLASS_$_MyBaseClass`, `_OBJC_METACLASS_$_MyBaseClass`, `_$sSo11MyBaseClassC0abC14SwiftExtensionE11swiftMethodyyF`.

## Control Flow
The test builds a fake dylib base class, links a category-bearing dylib with and without category merging, then builds a local base-class case and checks objdump metadata for category list removal, merged method lists, protocol/property preservation, and expected class/category names.
The RUN pipeline has 19 command lines; it starts with `rm -rf %t; split-file %s %t && cd %t` and finishes with `%no-fatal-warnings-lld -arch arm64 -dylib -objc_category_merging -o merge_cat_minimal_merge.dylib a64_fakedylib.dylib merge_cat_minimal_bad_`.

## Dependencies
Requires aarch64 and avoids Windows because the script uses `awk`; depends on `llvm-mc`, `%lld`, `llvm-objdump`, `FileCheck`, and split-file generated assembly members.
Additional source-local dependency signals: constraints: REQUIRES: aarch64; UNSUPPORTED: system-windows; tools: `llvm-mc`, `%lld`, `llvm-objdump`, `FileCheck`; split-file members: `a64_fakedylib.s`, `merge_cat_minimal.s`, `merge_base_class_minimal.s`, `MyBaseClassSwiftExtension.s`.

## Integration Points
Covers the Mach-O ObjC metadata merger, dead-strip/no-dead-strip behavior, dylib class references, method-list emission, and relative-method-list policy interactions.
It integrates with the LLVM lit test harness through `RUN:` substitutions and `FileCheck` expectations rather than through production code entry points in this file.

## Risks
High risk around pointer addends, category name handling, protocol/property list merging, duplicate method ordering, and accidentally changing metadata layout while still producing a linkable dylib.
Because this is a regression test, the main maintenance risk is that broad linker layout or diagnostic changes can require carefully auditing expected output rather than mechanically updating checks.

## Test/Build Signals
Passing signals are FileCheck prefixes for `NO_MERGE_CATS`, `MERGE_CATS`, `NO_MERGE_INTO_BASE`, and merged-base checks after successful arm64 dylib links.
Additional signals: check prefixes: `MERGE_CATS`, `MERGE_WARNING`, `NO_MERGE_CATS`, `NO_MERGE_INTO_BASE`, `YES_MERGE_INTO_BASE`, `YES_MERGE_INTO_BASE_SWIFT`; sample expected output: `REQUIRES: aarch64`; `UNSUPPORTED: system-windows`; `RUN: rm -rf %t; split-file %s %t && cd %t`.
