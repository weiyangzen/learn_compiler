# Research: sources/gcc/libgo/go/debug/gosym/pclinetest.s

## Purpose
This assembly fixture constructs handcrafted PC-line tables for `debug/gosym` testing. Instead of relying on compiler-emitted metadata, it encodes specific line deltas and records directly so the reader can be validated against known corner cases.

## Important APIs/Data Structures
The central symbols are `linefrompc`, `pcfromline`, and `main`, plus stub `runtime·morestack*` functions to satisfy the linker. The repeated `BYTE` directives are the real data structure: they form the encoded line table bytes that gosym decoders interpret.

## Control Flow
`main` simply calls `linefrompc` and `pcfromline` to keep the symbols live. The important control flow is conceptual: the encoded byte sequences model how line deltas should be traversed when mapping PCs to source lines and back.

## Dependencies
The file depends on Go assembler syntax, linker conventions, and inclusion of `pclinetest.h` to create known line positions. It also depends on stub `runtime·morestack` symbols because the linker expects them in this old-style assembly context.

## Integration Points
`debug/gosym` tests use the assembled output as a golden input for PC-line parsing. By keeping the tables manual, the tests isolate gosym logic from compiler heuristics and can cover odd transitions, repeated includes, and long delta runs.

## Risks
The fixture is brittle by design: changing any `BYTE` directive or include location shifts the intended decoding results. Old assembler syntax with middle-dot runtime symbols also ties the file to a particular toolchain dialect.

## Test/Build Signals
The inline comments explicitly describe the meaning of the byte streams, which is a direct test signal. The presence of many linker-placating `runtime·morestack` stubs shows this file's only job is to build a deterministic symbol and line-table artifact for tests.
