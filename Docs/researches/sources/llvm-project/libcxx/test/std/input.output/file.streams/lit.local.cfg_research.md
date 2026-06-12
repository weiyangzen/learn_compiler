# Research: sources/llvm-project/libcxx/test/std/input.output/file.streams/lit.local.cfg

## Purpose
This lit configuration applies local test-suite settings for libc++ file stream tests under `input.output/file.streams`.

## Important APIs/data structures
The important objects are lit configuration variables and feature predicates used to enable, disable, or parameterize stream tests in this directory.

## Control flow
Lit reads the file while discovering tests and applies the local configuration before compiling or running the child `.pass.cpp` and `.verify.cpp` files.

## Dependencies
The file depends on lit configuration state supplied by the surrounding libc++ test runner rather than C++ headers.

## Integration points
It sits between the libc++ test suite driver and all file-stream tests in this subtree, shaping which tests are runnable on a given platform.

## Risks
Incorrect local features can mask valid failures or run unsupported file-system/file-stream tests on platforms without the needed facilities.

## Test/build signals
The signal is indirect: test discovery should apply the configuration without Python errors, and affected child tests should be selected or skipped consistently.
