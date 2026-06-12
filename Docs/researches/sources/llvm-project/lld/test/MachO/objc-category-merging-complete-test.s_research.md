# Research: sources/llvm-project/lld/test/MachO/objc-category-merging-complete-test.s

## Purpose
This file is a Mach-O lld lit test for complete arm64 Objective-C category merging into categories and base classes. It carries embedded fixtures so the scenario is reproducible without reaching outside the listed test body.

## Important APIs and Data Structures
Assembly input defines Mach-O sections, symbols, relocations, and directives that are assembled with `llvm-mc` before lld is invoked. The significant data structures are Objective-C class/category metadata records, method lists, protocol lists, property lists, selector references, and category merge outputs. Representative symbols: `__OBJC_$_CATEGORY_MyBaseClass`, `__OBJC_$_CATEGORY_MyBaseClass_$_Category04`, `__OBJC_$_CATEGORY_MyBaseClass_$_Category02`, `_OBJC_CLASS_$_MyBaseClass`, `_OBJC_METACLASS_$_MyBaseClass`, `__objc_empty_cache`, `__attribute__`, `_objc_empty_cache`, `__TEXT`, `__text`. Representative sections or Mach-O names: `__OBJC_`, `__objc_empty_cache`, `__attribute__`, `__TEXT`, `__text`, `__DATA`, `__objc_ivar`, `__objc_data`, `__OBJC_CLASS_RO_`, `__OBJC_METACLASS_RO_`.

## Control Flow
The test begins by splitting embedded fixtures into a temporary directory, keeping object, archive, dylib, and text-list inputs deterministic. Assembly fixtures are assembled into Mach-O objects with the requested Apple target triple. One or more supporting dylibs are linked first so the main invocation can exercise load commands or symbol resolution against them. The produced Mach-O is inspected with object tools rather than executed, making binary layout and metadata the observable behavior. FileCheck prefixes drive separate assertions: `NO_MERGE_CATS`, `MERGE_CATS`, `MERGE_CATS_CLS`, `REQUIRES`, `RUN`, `MERGE_CATS-NEXT`, `NO_MERGE_CATS-NOT`, `NO_MERGE_CATS-NEXT`, `MERGE_CATS_CLS-NEXT`, `L_OBJC_IMAGE_INFO`.

## Dependencies
Tool dependencies visible in the file include `split-file`, `llvm-mc`, `llvm-objdump`, `FileCheck`, `count`. Lit feature constraints include `aarch64`. Embedded split-file fixtures include `a64_file1.s`, `a64_file2.s`.

## Integration Points
This test connects object-file parsing, Objective-C metadata analysis, dead stripping, category merging, and objc metadata dumping. It is relevant to both binary size optimizations and runtime-visible Objective-C behavior.

## Risks
Objective-C metadata tests have high coupling to record layout, selector/category naming, relative method-list options, and objdump formatting.

## Test and Build Signals
The file contains 1023 lines and 14 lit RUN command(s). Validation is primarily through `FileCheck` prefixes `NO_MERGE_CATS`, `MERGE_CATS`, `MERGE_CATS_CLS`, `REQUIRES`, `RUN`, `MERGE_CATS-NEXT`, `NO_MERGE_CATS-NOT`, `NO_MERGE_CATS-NEXT`, `MERGE_CATS_CLS-NEXT`, `L_OBJC_IMAGE_INFO`. It only runs when lit features match `aarch64`. Build signals come from `llvm-mc` assembly, `%lld` linking, and post-link inspection.
