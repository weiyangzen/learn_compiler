# Research: sources/linux/scripts/Makefile.host

## Purpose
`Makefile.host` provides Kbuild rules for compiling and linking host-side helper programs from C, C++, generated lexer/parser sources, and Rust crates.

## Important APIs/data structures
It derives `host-csingle`, `host-cmulti`, `host-cobjs`, `host-cxxmulti`, `host-cxxobjs`, and `host-rust` from `hostprogs` metadata. It defines `hostc_flags`, `hostcxx_flags`, `hostrust_flags`, flex/bison rules, and target lists.

## Control flow
The fragment classifies each host program by language and object composition, prefixes paths with `obj`, defines compile/link pattern rules, sets generated parser/lexer intermediate targets, and appends outputs to `targets`.

## Dependencies
It depends on `HOSTCC`, `HOSTCXX`, `HOSTRUSTC`, `LEX`, `YACC`, host linker flags/libs, and `Makefile.lib` helpers such as `multi_depend`.

## Integration points
`Makefile.build` includes it when a local Kbuild file declares `hostprogs`.

## Risks
Mixed C/C++ host tools must declare object lists correctly or link with the wrong compiler. Rust host tools are only suitable when a Rust toolchain is required.

## Test/build signals
Expected signals are host executables and object files built with `HOSTCC`, `HOSTCXX`, or `HOSTRUSTC`, plus generated `.lex.c`/`.tab.c` files when needed.
