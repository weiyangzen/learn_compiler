# Research: sources/llvm-project/cross-project-tests/intrinsic-header-tests/README.txt

## Purpose

`README.txt` describes the intrinsic-header test directory as a collection of checks that clang intrinsic headers lower to expected assembly.

## Important APIs/Data Structures

The file does not define code APIs. It establishes the directory-level intent: compile source using clang intrinsic headers and verify generated assembly.

## Control Flow

There is no executable flow in this README. Actual control flow lives in individual lit tests that compile C sources and pipe assembly to FileCheck.

## Dependencies

The documented tests depend on clang, target-specific intrinsic headers, target backends, and FileCheck.

## Integration Points

This README provides context for `wasm_simd128.c` and other potential intrinsic-header tests. The local lit config disables the directory when clang is unavailable.

## Risks

Because the README is brief, it does not document target-specific feature requirements; those must remain in individual tests.

## Test/Build Signals

There is no direct build signal. Directory health is measured by individual intrinsic-header tests producing expected assembly under FileCheck.
