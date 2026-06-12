# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/symbolizer/scripts/global_symbols.txt

## Purpose
`global_symbols.txt` is the allowlist of global and undefined symbols expected from the internal sanitizer symbolizer object.

## Important APIs/Data Structures
The file is data rather than code. Entries list symbol names and symbol kinds such as `U`, `T`, and weak `w`, including sanitizer internal functions, exported `__sanitizer_symbolize_*` APIs, libc calls, pthread interceptors, and compiler helper routines.

## Control Flow
`build_symbolizer.sh` filters comments and blank lines, sorts this file, compares it against `nm -f posix -g symbolizer.o`, and fails if unexpected new global symbols appear.

## Dependencies
It depends on the symbol names emitted by LLVM, libc++, zlib, compiler builtins, sanitizer wrappers, and target architecture code generation.

## Integration Points
The file is the symbol hygiene contract for the internal symbolizer build, keeping sanitizer runtimes aware of every external dependency pulled in by embedded LLVM symbolization.

## Risks
The list is sensitive to compiler, libc, and LLVM dependency changes. Over-broad allowances can hide new unsafe dependencies; stale missing entries fail the build when legitimate dependencies are introduced.

## Test/Build Signals
Build signal is a clean diff in `build_symbolizer.sh`. Review signal is that exported `T` entries are limited to the sanitizer symbolization API while other dependencies are explicit and expected.
