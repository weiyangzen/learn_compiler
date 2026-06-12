# Research: sources/llvm-project/lld/test/MachO/objc-category-conflicts.s

## Purpose
This file is a Mach-O lld lit test for Objective-C category/class conflict diagnostics and metadata preservation. It carries embedded fixtures so the scenario is reproducible without reaching outside the listed test body.

## Important APIs and Data Structures
Assembly input defines Mach-O sections, symbols, relocations, and directives that are assembled with `llvm-mc` before lld is invoked. The significant data structures are Objective-C class/category metadata records, method lists, protocol lists, property lists, selector references, and category merge outputs. Representative symbols: `__DATA`, `__objc_catlist`, `__OBJC_$_CATEGORY_Foo_$_Cat1`, `__objc_nlcatlist`, `__objc_const`, `_OBJC_CLASS_$_Foo`, `__OBJC_$_CATEGORY_INSTANCE_METHODS_Foo_$_Cat1`, `__OBJC_$_CATEGORY_CLASS_METHODS_Foo_$_Cat1`, `__objc_imageinfo`, `__OBJC_$_CATEGORY_Foo_$_Cat2`. Representative sections or Mach-O names: `__DATA`, `__objc_catlist`, `__OBJC_`, `__objc_nlcatlist`, `__objc_const`, `__objc_imageinfo`, `__objc_data`, `__objc_empty_cache`, `__OBJC_CLASS_RO_`, `__OBJC_METACLASS_RO_`.

## Control Flow
The test begins by splitting embedded fixtures into a temporary directory, keeping object, archive, dylib, and text-list inputs deterministic. Assembly fixtures are assembled into Mach-O objects with the requested Apple target triple. One or more supporting dylibs are linked first so the main invocation can exercise load commands or symbol resolution against them. FileCheck prefixes drive separate assertions: `CATCLS,CATCAT`, `CATCAT`, `CATCLS_W_SYM,CATCAT_W_SYM`, `CATCAT_W_SYM`, `REQUIRES`, `RUN`, `CATCLS`, `CATCLS-NEXT`, `CATCAT-NEXT`, `CATCLS_W_SYM`.

## Dependencies
Tool dependencies visible in the file include `split-file`, `llvm-mc`, `FileCheck`, `not`. Lit feature constraints include `x86`. Embedded split-file fixtures include `cat1.s`, `cat2.s`, `klass.s`, `klass-with-no-rodata.s`, `objc-macros.s`.

## Integration Points
This test connects object-file parsing, Objective-C metadata analysis, dead stripping, category merging, and objc metadata dumping. It is relevant to both binary size optimizations and runtime-visible Objective-C behavior.

## Risks
Objective-C metadata tests have high coupling to record layout, selector/category naming, relative method-list options, and objdump formatting. The large number of RUN lines means a single fixture change can affect several independent assertions in one file.

## Test and Build Signals
The file contains 363 lines and 26 lit RUN command(s). Validation is primarily through `FileCheck` prefixes `CATCLS,CATCAT`, `CATCAT`, `CATCLS_W_SYM,CATCAT_W_SYM`, `CATCAT_W_SYM`, `REQUIRES`, `RUN`, `CATCLS`, `CATCLS-NEXT`, `CATCAT-NEXT`, `CATCLS_W_SYM`, `CATCLS_W_SYM-NEXT`, `CATCAT_W_SYM-NEXT`. It only runs when lit features match `x86`. Build signals come from `llvm-mc` assembly, `%lld` linking, and post-link inspection.
