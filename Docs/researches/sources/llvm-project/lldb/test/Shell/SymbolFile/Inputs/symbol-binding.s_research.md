# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/Inputs/symbol-binding.s

## Purpose
This assembly fixture defines local, global, weak, sized, and sizeless symbols to support tests of symbol binding and size preference.

## Important APIs/data structures
The `.text` section includes labels `sizeless`, `sizeful`, `case1_local`, `case1_global`, `case2_local`, `case2_weak`, `case3_weak`, and `case3_global`, with `.globl`, `.weak`, and `.size` directives.

## Control flow
The file is pure data/code-label assembly; it emits bytes around symbols so consumers can inspect overlapping addresses and binding rules.

## Dependencies
It depends on an assembler that understands ELF-style `.globl`, `.weak`, and `.size` directives.

## Integration points
It supports LLDB symbol resolution tests that choose between local/global/weak symbols and sized/sizeless entries at the same address.

## Risks
Reordering labels or changing emitted byte counts can alter address overlaps and invalidate binding-precedence expectations.

## Test/build signals
Signals are indirect through downstream symbol lookup tests, which should observe the intended symbol names, bindings, and size metadata.
