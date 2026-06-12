# Research: sources/linux/samples/bpf/asm_goto_workaround.h

## Purpose
Shims kernel compiler macros so BPF sample sources can be compiled by clang into BPF despite inline assembly macro incompatibilities.

## Important APIs/Data Structures
It undefines and redefines `asm_goto_output`, normalizes `asm_inline` to `asm`, and redefines `volatile(...)` to an empty volatile asm.

## Control Flow
The header is pre-included by the BPF Makefile for legacy BPF object compilation. It conditionally rewrites macros after including `linux/types.h`.

## Dependencies
Depends on kernel compiler macro definitions from included headers and clang behavior for BPF target compilation.

## Integration Points
Referenced by `samples/bpf/Makefile` with `-include asm_goto_workaround.h`. It prevents kernel headers from exposing constructs unsupported in this BPF compile mode.

## Risks
Macro rewriting is broad and could mask real usage errors if included beyond the intended BPF sample compilation path. It is a workaround rather than a semantic replacement for unsupported asm.

## Test/Build Signals
Successful clang/LLVM compilation of legacy `*_kern.c` BPF samples is the relevant signal, especially on architectures whose headers define `asm_inline` or `asm_goto_output`.
