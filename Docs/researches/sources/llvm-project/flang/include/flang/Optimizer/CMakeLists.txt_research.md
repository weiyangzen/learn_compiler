# Research: sources/llvm-project/flang/include/flang/Optimizer/CMakeLists.txt

## Purpose

This CMake file declares the optimizer include-tree subdirectories that participate in Flang's generated headers and dialect/pass interfaces.

## Important APIs and Data Structures

The only CMake API used is `add_subdirectory`. It adds `CodeGen`, `Dialect`, `HLFIR`, `Transforms`, `OpenACC`, and `OpenMP`.

## Control Flow

CMake processes this file top to bottom and descends into each named subdirectory. Those child directories define TableGen invocations and generated include targets for optimizer components.

## Dependencies

The file depends on the named subdirectories existing and each child CMake file being valid in the broader Flang/LLVM CMake environment.

## Integration Points

It is the top-level optimizer include entry for generated pass, dialect, transform, OpenACC, OpenMP, and HLFIR headers. Parent CMake files include it to build the optimizer public include artifacts.

## Risks

Removing or reordering subdirectories can break generated-header availability for downstream targets. Adding a subdirectory here without matching CMake contents or target dependencies will fail configuration.

## Test/Build Signals

Build signals are CMake configure success, generated include target availability, and successful rebuilds of dependent Flang libraries. There is no runtime test surface in this file.
