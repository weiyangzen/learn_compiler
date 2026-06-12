# Research: sources/llvm-project/compiler-rt/test/orc/TestCases/Darwin/arm64/Inputs/objc-Foo-foo-class-method.S

## Purpose
This file is a ORC Mach-O Objective-C metadata regression for Darwin/arm64. It models Objective-C classes, categories, methods, protocols, or image-info sections for Darwin JIT linking.

## Important APIs/data structures
defines or references key symbols `_OBJC_METACLASS_$_Foo`, `_OBJC_CLASS_$_Foo`, `l_OBJC_CLASS_NAME_`, `l_OBJC_METH_VAR_NAME_`, `l_OBJC_METH_VAR_TYPE_`, `__OBJC_$_CLASS_METHODS_Foo`, `__OBJC_METACLASS_RO_$_Foo`, `__OBJC_CLASS_RO_$_Foo`, `l_OBJC_LABEL_CLASS_$`, `L_OBJC_IMAGE_INFO`; uses object sections `__TEXT,__text,regular,pure_instructions`, `__TEXT,__objc_classname,cstring_literals`, `__TEXT,__objc_methname,cstring_literals`, `__TEXT,__objc_methtype,cstring_literals`, `__DATA,__objc_const`, `__DATA,__objc_data`, `__DATA,__objc_classlist,regular,no_dead_strip`, `__DATA,__objc_imageinfo,regular,no_dead_strip`.

## Control flow
This assembly is linked as an input object; control reaches exported labels only when another test calls or loads them, while section records provide metadata to the linker/runtime.

## Dependencies
Dependencies are implicit in the compiler-rt lit harness and the platform assembler/linker selected by the parent suite.

## Integration points
Integrates with ORC through llvm-jitlink or lli ORC JITLink invocations and the compiler-rt ORC runtime archive selected by `test/orc/lit.cfg.py`.

## Risks
object-format section names, relocations, and symbol spellings are architecture-sensitive; Objective-C metadata layout is tied to Darwin Mach-O conventions.

## Test/build signals
No inline lit directives are present; this file is consumed as support input or suite configuration rather than as a standalone test command stream. No FileCheck patterns are embedded in this file.
