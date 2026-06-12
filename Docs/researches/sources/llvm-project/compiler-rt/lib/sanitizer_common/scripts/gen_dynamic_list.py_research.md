# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/scripts/gen_dynamic_list.py

## Purpose
`gen_dynamic_list.py` generates linker dynamic-list or version-script contents for sanitizer runtime exports based on symbols found in static libraries plus optional extra symbol files.

## Important APIs/Data Structures
The command-line API accepts `--version-list`, repeated `--extra`, one or more `libraries`, required `--nm-executable`, and required `-o/--output`. Key helpers are `get_global_functions()` and `main()`; exported-symbol policy is encoded in `new_delete` and `versioned_functions` sets.

## Control Flow
The script invokes `nm`, collects global text/weak symbols and PowerPC descriptors, exports C++ new/delete operators, sanitizer interceptors, selected original functions, and `__sanitizer_*` interfaces, appends extra-file entries, sorts the result, and writes an ld-compatible list.

## Dependencies
It depends on Python 3, `argparse`, `os`, `re`, `subprocess`, `platform`, an `nm` executable or `NM` environment override, and linker support for the generated syntax.

## Integration Points
Compiler-rt build rules use it to control which sanitizer runtime symbols are globally visible from shared runtimes or versioned exports.

## Risks
Parsing assumes traditional `nm` column layout. Versioned-function handling avoids known gold linker issues and must stay in sync with interceptor policy. PowerPC data-symbol descriptors are handled specially. Extra files are trusted verbatim.

## Test/Build Signals
Build signals include a generated output file containing braces, optional `global:`/`local:` blocks, sorted symbols, and successful downstream linking with only intended sanitizer exports.
