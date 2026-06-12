# Research: sources/llvm-project/compiler-rt/test/orc/TestCases/Darwin/x86-64/objc-protocol-ref.S

## Purpose
This file is a ORC Mach-O Objective-C metadata regression for Darwin/x86-64. It models Objective-C classes, categories, methods, protocols, or image-info sections for Darwin JIT linking. Source comments note: Test that we register protocol reference metadata. Without registration, protocol pointers will not be uniqued correctly and @protocol(NSObject) will

## Important APIs/data structures
defines or references key symbols `_main`, `__OBJC_PROTOCOL_$_NSObject`, `__OBJC_LABEL_PROTOCOL_$_NSObject`, `__OBJC_PROTOCOL_REFERENCE_$_NSObject`, `L_OBJC_CLASS_NAME_`, `L_.str`, `L_OBJC_IMAGE_INFO`; uses object sections `__TEXT,__text,regular,pure_instructions`, `__TEXT,__objc_classname,cstring_literals`, `__DATA,__data`, `__DATA,__objc_protolist,coalesced,no_dead_strip`, `__DATA,__objc_protorefs,coalesced,no_dead_strip`, `__TEXT,__cstring,cstring_literals`, `__DATA,__objc_imageinfo,regular,no_dead_strip`.
High-signal call sites or macros include `protocol`, `_NSObject`, `str`.

## Control flow
The assembled test enters `main`, performs the small platform-specific operation encoded in assembly, and returns a status consumed by llvm-jitlink or the lit runner.

## Dependencies
Depends on `%clang`, `%llvm_jitlink`, `not`.

## Integration points
Integrates with ORC through llvm-jitlink or lli ORC JITLink invocations and the compiler-rt ORC runtime archive selected by `test/orc/lit.cfg.py`.

## Risks
platform or feature gating must stay synchronized with actual runtime support; object-format section names, relocations, and symbol spellings are architecture-sensitive; Objective-C metadata layout is tied to Darwin Mach-O conventions.

## Test/build signals
2 RUN command(s), 1 REQUIRES marker(s). Representative RUN command: `%clang -c -o %t.o %s` Additional RUN lines cover 1 further compile/link/run step(s). Required features: `jit-compatible-osx-swift-runtime`. No FileCheck patterns are embedded in this file.
