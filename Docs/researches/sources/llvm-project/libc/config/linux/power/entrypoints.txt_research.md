# Research: sources/llvm-project/libc/config/linux/power/entrypoints.txt

## Purpose
Defines a placeholder-like Power Linux LLVM libc entrypoint configuration.

## Important APIs/data structures
The file declares `TARGET_LIBC_ENTRYPOINTS`, `TARGET_LIBM_ENTRYPOINTS`, `TARGET_LIBMVEC_ENTRYPOINTS`, and the combined `TARGET_LLVMLIBC_ENTRYPOINTS`, but the source lists are empty.

## Control flow
CMake creates empty lists and combines them without conditions.

## Dependencies
No source entrypoint targets are required by this file, aside from the consuming build machinery tolerating empty lists.

## Integration points
Provides the Power target hook for the same configuration pipeline used by fuller Linux targets.

## Risks
An empty public symbol surface may surprise users or downstream scripts expecting Linux parity. Future additions must coordinate with currently empty headers.

## Test/build signals
Configure should succeed with empty lists. Any attempt to build or install functional libc APIs for Power would reveal the current lack of selected entrypoints.
