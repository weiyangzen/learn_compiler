# Research: sources/llvm-project/lldb/unittests/Process/POSIX/NativeProcessELFTest.cpp

## Purpose
This file tests `NativeProcessELF` helpers for reading auxiliary-vector values and locating the runtime linker debug info address in ELF process memory.

## Important APIs and Data Structures
`MockProcessELF` exposes `GetAuxValue` and templated `GetELFImageInfoAddress`. `CreateAuxvData` serializes `AuxVector` entries with `DataEncoder`. Tests use ELF structs `Elf32_Ehdr`, `Elf32_Phdr`, `Elf32_Dyn`, `FakeMemory`, `DataExtractor`, and `LLDB_INVALID_ADDRESS`.

## Control Flow
Tests construct mocked process objects with i386 Linux arch, provide fake auxv buffers via `GetAuxvData`, and in image-info tests install fake contiguous memory containing program headers and a dynamic entry. The code then checks either the address of `DT_DEBUG` or invalid-address behavior when no debug entry exists.

## Dependencies
Dependencies include native process test utilities, POSIX ELF process support, LLDB data buffer/encoder/extractor APIs, LLVM ELF definitions, and GoogleMock.

## Integration Points
The file exercises the POSIX process plugin's bridge from auxv and process memory to dynamic loader rendezvous discovery.

## Risks
The fake memory layout is 32-bit specific and simplified. Template coverage does not exercise 64-bit ELF here.

## Test/Build Signals
Passing confirms auxv lookup, PT_PHDR load-base calculation, PT_DYNAMIC scanning, and missing-`DT_DEBUG` fallback behavior.
