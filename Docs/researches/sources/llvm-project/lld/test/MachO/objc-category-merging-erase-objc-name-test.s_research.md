# Research: sources/llvm-project/lld/test/MachO/objc-category-merging-erase-objc-name-test.s

## Purpose
This file is a Mach-O lld lit test for category merging when Objective-C name references can be erased or coalesced.

## Important APIs and Data Structures
Assembly input defines Mach-O sections, symbols, relocations, and directives that are assembled with `llvm-mc` before lld is invoked. The significant data structures are Objective-C class/category metadata records, method lists, protocol lists, property lists, selector references, and category merge outputs. Representative symbols: `__OBJC_$_CATEGORY_MyBaseClass_$_Category01`, `__OBJC_$_CATEGORY_MyBaseClass_$_Category02`, `__DATA_CONST`, `__objc_classlist`, `_OBJC_CLASS_$_MyBaseClass`, `_OBJC_METACLASS_$_MyBaseClass`, `__objc_protolist`, `__OBJC_PROTOCOL_$_MyTestProtocol`, `__objc_imageinfo`, `__attribute__`. Representative sections or Mach-O names: `__OBJC_`, `__DATA_CONST`, `__objc_classlist`, `__objc_protolist`, `__OBJC_PROTOCOL_`, `__objc_imageinfo`, `__attribute__`, `__TEXT`, `__text`, `__DATA`.

## Control Flow
Assembly fixtures are assembled into Mach-O objects with the requested Apple target triple. One or more supporting dylibs are linked first so the main invocation can exercise load commands or symbol resolution against them. The produced Mach-O is inspected with object tools rather than executed, making binary layout and metadata the observable behavior. FileCheck prefixes drive separate assertions: `MERGE_CATS`, `REQUIRES`, `RUN`, `MERGE_CATS-NOT`, `MERGE_CATS-NEXT`, `L_OBJC_IMAGE_INFO`.

## Dependencies
Tool dependencies visible in the file include `llvm-mc`, `llvm-objdump`, `FileCheck`, `not`, `count`. Lit feature constraints include `aarch64`.

## Integration Points
This test connects object-file parsing, Objective-C metadata analysis, dead stripping, category merging, and objc metadata dumping. It is relevant to both binary size optimizations and runtime-visible Objective-C behavior.

## Risks
Objective-C metadata tests have high coupling to record layout, selector/category naming, relative method-list options, and objdump formatting.

## Test and Build Signals
The file contains 308 lines and 4 lit RUN command(s). Validation is primarily through `FileCheck` prefixes `MERGE_CATS`, `REQUIRES`, `RUN`, `MERGE_CATS-NOT`, `MERGE_CATS-NEXT`, `L_OBJC_IMAGE_INFO`. It only runs when lit features match `aarch64`. Build signals come from `llvm-mc` assembly, `%lld` linking, and post-link inspection.
