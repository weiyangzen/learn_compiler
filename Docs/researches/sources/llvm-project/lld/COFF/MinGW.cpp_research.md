# Research: sources/llvm-project/lld/COFF/MinGW.cpp

## Purpose
`MinGW.cpp` implements MinGW-specific COFF linker behavior: automatic export filtering, `.def` file writing, and GNU-style `-wrap` symbol rewriting.

## Important APIs and Data Structures
`AutoExporter` owns exclusion sets for libraries, objects, symbols, prefixes, and suffixes, plus a reference to manual exclusions. Public functions are `writeDefFile`, `addWrappedSymbols`, and `wrapSymbols`. `WrappedSymbol` records in the symbol table connect original, `__real_`, and `__wrap_` symbols.

## Control Flow
The `AutoExporter` constructor initializes default exclusion rules for CRT/runtime/import symbols, with x86 and non-x86 differences and ARM64EC exclusions. `shouldExport` rejects unsuitable symbol kinds, excluded names, import-shadowed symbols, missing files, excluded libraries, and startup objects. `writeDefFile` writes an `EXPORTS` list and marks non-code exports as `DATA`. `addWrappedSymbols` scans `OPT_wrap`, creates undefined `__real_` and `__wrap_` symbols, defers undefined diagnostics, prevents LTO inlining, and marks relevant symbols used. `wrapSymbols` builds a replacement map and rewrites object-file symbol pointers in parallel, including `__imp_` local import handling.

## Dependencies
This file depends on `MinGW.h`, `COFFLinkerContext`, `Driver`, `InputFiles`, `SymbolTable`, LLVM dense containers, parallel algorithms, path utilities, time profiling, and raw streams.

## Integration Points
Auto-exporting feeds DLL export generation. `.def` output is used when configured by MinGW-compatible options. Wrapping integrates with symbol resolution, LTO symbol resolutions in `LTO.cpp`, and object-file relocation symbol pointers through `ObjFile::getMutableSymbols`.

## Risks
Default exclusion lists encode toolchain compatibility and can easily over-export or hide needed symbols. `-wrap` mutates symbol pointers after input parsing, so it must run before final undefined resolution and before consumers assume symbol pointer identity is stable. Import wrapping has extra complexity for `__imp_` symbols and local imports.

## Test and Build Signals
Tests should cover `--export-all-symbols`, manual excludes, whole-archive interaction, x86 decoration, ARM64EC exclusions, `.def` generation, `-wrap`, `__real_`/`__wrap_`, LTO no-inline behavior, and import symbol wrapping. Build signals follow symbol table and option ID changes.

