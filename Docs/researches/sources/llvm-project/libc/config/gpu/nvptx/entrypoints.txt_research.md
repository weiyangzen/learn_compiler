# Research: sources/llvm-project/libc/config/gpu/nvptx/entrypoints.txt

## Purpose
Defines the LLVM libc entrypoint inventory for the NVPTX GPU target, splitting symbols into `TARGET_LIBC_ENTRYPOINTS`, `TARGET_LIBM_ENTRYPOINTS`, and the combined `TARGET_LLVMLIBC_ENTRYPOINTS`.

## Important APIs/data structures
The main data structures are CMake lists of target labels such as `libc.src.string.memcpy`, `libc.src.math.sin`, and `libc.src.stdio.printf`. The file is organized by public C header groups and includes large math coverage, C23 `_Float16`, bfloat16, complex, stdio, stdlib, locale, wchar, and string families.

## Control flow
CMake evaluates list definitions in order, then composes `TARGET_LLVMLIBC_ENTRYPOINTS` from libc and libm lists. Disabled `fromfp` and `ufromfp` entries remain commented, so they are not selected.

## Dependencies
Every listed label depends on the corresponding LLVM libc source target existing elsewhere in the build. Math and printf coverage imply dependencies on GPU-capable implementations of floating-point, formatting, locale, and memory allocation support.

## Integration points
This file feeds the target configuration layer that decides which LLVM libc objects are exported for NVPTX. It must remain aligned with `headers.txt`, implementation target names, and GPU start/runtime support.

## Risks
The list exposes many host-like APIs on a GPU target, including stdio and allocator entrypoints marked with a TODO, so unsupported runtime behavior can slip through if symbols build but are incomplete. Commented broken math entries indicate known correctness or build gaps.

## Test/build signals
Build success requires all active target labels to resolve for NVPTX. GPU libc tests and any full build using this config are the primary signal that the inventory is coherent.
