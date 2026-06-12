# Research: sources/llvm-project/compiler-rt/test/orc/TestCases/Darwin/x86-64/trivial-objc-methods.S

## Purpose
This file is a ORC Mach-O Objective-C metadata regression for Darwin/x86-64. It models Objective-C classes, categories, methods, protocols, or image-info sections for Darwin JIT linking. Source comments note: Test that Objective-C class and instance methods work.

## Important APIs/data structures
defines or references key symbols `_main`, `_OBJC_METACLASS_$_ZeroGen`, `_OBJC_CLASS_$_ZeroGen`, `LBB2_3`, `LBB2_2`, `L_OBJC_CLASS_NAME_`, `L_OBJC_METH_VAR_NAME_`, `L_OBJC_METH_VAR_TYPE_`, `__OBJC_$_CLASS_METHODS_ZeroGen`, `__OBJC_METACLASS_RO_$_ZeroGen`; uses object sections `__TEXT,__text,regular,pure_instructions`, `__TEXT,__objc_classname,cstring_literals`, `__TEXT,__objc_methname,cstring_literals`, `__TEXT,__objc_methtype,cstring_literals`, `__DATA,__objc_const`, `__DATA,__objc_data`, `__DATA,__objc_classrefs,regular,no_dead_strip`, `__DATA,__objc_selrefs,literal_pointers,no_dead_strip`.
High-signal call sites or macros include `_`, `GOTPCREL`, `_OBJC_SELECTOR_REFERENCES_`.

## Control flow
The assembled test enters `main`, performs the small platform-specific operation encoded in assembly, and returns a status consumed by llvm-jitlink or the lit runner.

## Dependencies
Depends on `%clang`, `%llvm_jitlink`, `objc_msgSend`.

## Integration points
Integrates with ORC through llvm-jitlink or lli ORC JITLink invocations and the compiler-rt ORC runtime archive selected by `test/orc/lit.cfg.py`.

## Risks
platform or feature gating must stay synchronized with actual runtime support; object-format section names, relocations, and symbol spellings are architecture-sensitive; Objective-C metadata layout is tied to Darwin Mach-O conventions.

## Test/build signals
2 RUN command(s), 1 REQUIRES marker(s). Representative RUN command: `%clang -c -o %t %s` Additional RUN lines cover 1 further compile/link/run step(s). Required features: `jit-compatible-osx-swift-runtime`. No FileCheck patterns are embedded in this file.
