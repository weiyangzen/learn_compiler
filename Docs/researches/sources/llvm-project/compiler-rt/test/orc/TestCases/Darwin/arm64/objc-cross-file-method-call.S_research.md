# Research: sources/llvm-project/compiler-rt/test/orc/TestCases/Darwin/arm64/objc-cross-file-method-call.S

## Purpose
This file is a ORC Mach-O Objective-C metadata regression for Darwin/arm64. It models Objective-C classes, categories, methods, protocols, or image-info sections for Darwin JIT linking. Source comments note: Test that calls to Objective-C methods in other files work.

## Important APIs/data structures
defines or references key symbols `_main`, `_OBJC_CLASSLIST_REFERENCES_$_`, `l_OBJC_METH_VAR_NAME_`, `_OBJC_SELECTOR_REFERENCES_`, `L_OBJC_IMAGE_INFO`; uses object sections `__TEXT,__text,regular,pure_instructions`, `__DATA,__objc_classrefs,regular,no_dead_strip`, `__TEXT,__objc_methname,cstring_literals`, `__DATA,__objc_selrefs,literal_pointers,no_dead_strip`, `__DATA,__objc_imageinfo,regular,no_dead_strip`.

## Control flow
The assembled test enters `main`, performs the small platform-specific operation encoded in assembly, and returns a status consumed by llvm-jitlink or the lit runner.

## Dependencies
Depends on `%clang`, `%llvm_jitlink`, `objc_msgSend`.

## Integration points
Integrates with ORC through llvm-jitlink or lli ORC JITLink invocations and the compiler-rt ORC runtime archive selected by `test/orc/lit.cfg.py`.

## Risks
platform or feature gating must stay synchronized with actual runtime support; object-format section names, relocations, and symbol spellings are architecture-sensitive; Objective-C metadata layout is tied to Darwin Mach-O conventions.

## Test/build signals
3 RUN command(s), 1 REQUIRES marker(s). Representative RUN command: `%clang -c -o %t.o %s` Additional RUN lines cover 2 further compile/link/run step(s). Required features: `jit-compatible-osx-swift-runtime`. No FileCheck patterns are embedded in this file.
