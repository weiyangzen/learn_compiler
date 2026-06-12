# Research: sources/llvm-project/compiler-rt/test/orc/TestCases/Darwin/x86-64/Inputs/standalone-ctor-and-cxa-atexit-dtor.S

## Purpose
This file is a ORC initializer/destructor regression for Darwin/x86-64. It checks that JIT-linked constructors, destructors, atexit hooks, and priority initializers execute in the expected order. Source comments note: Contains a static initializer and deinitializer registered with ___cxa_atexit. dlopen-ing/dlclose-ing will print "constructor" and

## Important APIs/data structures
defines or references key symbols `_deinitializer`, `_I`, `_initializer`, `L_str`, `L_str.2`; uses object sections `__TEXT,__text,regular,pure_instructions`, `__TEXT,__StaticInit,regular,pure_instructions`, `__DATA,__mod_init_func,mod_init_funcs`, `__TEXT,__cstring,cstring_literals`.
High-signal call sites or macros include `L_str`, `GOTPCREL`, `_I`, `___dso_handle`.

## Control flow
This assembly is linked as an input object; control reaches exported labels only when another test calls or loads them, while section records provide metadata to the linker/runtime.

## Dependencies
Depends on `__cxa_atexit`, `dlopen`.

## Integration points
Integrates with ORC through llvm-jitlink or lli ORC JITLink invocations and the compiler-rt ORC runtime archive selected by `test/orc/lit.cfg.py`.

## Risks
object-format section names, relocations, and symbol spellings are architecture-sensitive; dynamic loader lifetime semantics vary by platform.

## Test/build signals
No inline lit directives are present; this file is consumed as support input or suite configuration rather than as a standalone test command stream. No FileCheck patterns are embedded in this file.
