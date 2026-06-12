# Research: sources/llvm-project/libc/src/stdbit/CMakeLists.txt

## Purpose
Defines the LLVM libc stdbit entrypoint build matrix for C23-style unsigned integer bit operations.

## Important APIs/Data Structures
The declare_dependencies CMake function creates stdc_<operation>_u<suffix> entrypoints for suffixes c, s, i, l, and ll.

## Control Flow
The build first registers operations backed by src/__support/CPP/bit, then registers first_* and count_zeros operations backed by src/__support/math_extras.

## Dependencies
Depends on libc.src.__support.CPP.bit for count/width/floor/ceil/single-bit helpers and libc.src.__support.math_extras for first-bit and count_zeros helpers.

## Integration Points
Each generated target maps a public stdbit function to a tiny wrapper source/header pair in this directory.

## Risks
The matrix is regular; adding an operation or suffix requires both source/header files to exist with names matching the CMake pattern.

## Test/Build Signals
CMake target generation is the build signal. Per-function behavior is validated by tests for all suffix widths and zero/boundary values.
