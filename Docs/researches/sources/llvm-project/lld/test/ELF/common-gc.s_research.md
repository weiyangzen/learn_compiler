# Research: sources/llvm-project/lld/test/ELF/common-gc.s

## Purpose
Verifies that garbage collection can discard unreferenced ELF common symbols while retaining referenced common storage.

## Important APIs/Data Structures
Uses `.comm bar,4,4` and `.comm foo,4,4`; `_start` contains a reference to `foo` so only `foo` is live under `--gc-sections`.

## Control Flow
The object is linked once normally and once with `-gc-sections`. `llvm-readobj` compares `.bss` size and symbol table membership between the two outputs.

## Dependencies
Requires x86, `llvm-mc`, `ld.lld`, `llvm-readobj`, and `FileCheck`; the test is self-contained.

## Integration Points
Exercises lld's common-symbol allocation into `.bss` and GC liveness marking for common symbols referenced from live code/data.

## Risks
A regression could allocate all COMMON symbols despite GC, discard the referenced common symbol, or compute `.bss` size/alignment incorrectly.

## Test/Build Signals
Without GC `.bss` size is 8 and both `bar`/`foo` appear; with GC `.bss` size is 4 and `bar` is absent.
