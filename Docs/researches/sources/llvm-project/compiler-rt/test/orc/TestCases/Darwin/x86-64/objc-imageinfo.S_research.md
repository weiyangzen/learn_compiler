# Research: sources/llvm-project/compiler-rt/test/orc/TestCases/Darwin/x86-64/objc-imageinfo.S

## Purpose
This file is a ORC Mach-O Objective-C metadata regression for Darwin/x86-64. It models Objective-C classes, categories, methods, protocols, or image-info sections for Darwin JIT linking. Source comments note: Test merging of __objc_imageinfo flags and ensure we can run mixed objc and swift code in a single jit dylib.

## Important APIs/data structures
defines or references key symbols `_main`, `_objc1`, `_objc2`, `_objc3`, `_swift4`, `_swift5`, `_swift59`, `L_OBJC_IMAGE_INFO`; uses object sections `__TEXT,__text,regular,pure_instructions`, `__DATA,__objc_imageinfo,regular,no_dead_strip`.

## Control flow
The assembled test enters `main`, performs the small platform-specific operation encoded in assembly, and returns a status consumed by llvm-jitlink or the lit runner.

## Dependencies
Depends on `%clang`, `%llvm_jitlink`, `FileCheck`, `not`.

## Integration points
Integrates with ORC through llvm-jitlink or lli ORC JITLink invocations and the compiler-rt ORC runtime archive selected by `test/orc/lit.cfg.py`.

## Risks
platform or feature gating must stay synchronized with actual runtime support; object-format section names, relocations, and symbol spellings are architecture-sensitive; diagnostic or output wording changes can make checks brittle; Objective-C metadata layout is tied to Darwin Mach-O conventions.

## Test/build signals
36 RUN command(s), 1 REQUIRES marker(s). Representative RUN command: `rm -rf %t` Additional RUN lines cover 35 further compile/link/run step(s). Required features: `system-darwin && asserts`. No FileCheck patterns are embedded in this file.
