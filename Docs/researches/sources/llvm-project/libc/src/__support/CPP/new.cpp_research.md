# Research: sources/llvm-project/libc/src/__support/CPP/new.cpp

## Purpose
Defines libc-internal replacement delete operators declared by `new.h`.

## Important APIs/Data Structures
Implements unsized, aligned, sized, and sized-aligned `operator delete` variants, forwarding to `free` or aligned free where required by platform/compiler configuration.

## Control Flow
Each delete operator receives a pointer and releases it through libc allocation functions; sized arguments are ignored except for signature matching.

## Dependencies
Depends on `new.h`, allocation proxy headers, support common code, and compiler/OS properties.

## Integration Points
Linked through CMake object library `new` so libc call sites can use internal delete implementations without globally replacing application delete symbols.

## Risks
Linkage names and platform conditions are delicate; mismatches can either fail linking or replace application-wide operators unintentionally.

## Test/Build Signals
Build signal is compiling `libc.src.__support.CPP.new` and linking code that uses delete/delete[] with libc internal names.
