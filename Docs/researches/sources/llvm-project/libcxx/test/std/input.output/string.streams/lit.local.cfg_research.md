# Research: sources/llvm-project/libcxx/test/std/input.output/string.streams/lit.local.cfg

## Purpose
This lit configuration disables the string stream test subtree when libc++ is built with `no-localization`. String stream tests rely on non-trivial iostream support that is unavailable in that configuration.

## Important APIs/Data Structures
- `config.available_features` is inspected for `no-localization`.
- `config.unsupported` is set to mark the directory unsupported.

## Control Flow
- Lit loads this file during test discovery.
- If `no-localization` is present, tests in the local subtree are reported unsupported instead of run.

## Dependencies
- Depends on LLVM lit configuration objects.
- No C++ library headers are used.

## Integration Points
- Controls feature-based execution for string stream conformance tests.
- Keeps unsupported no-localization builds from producing irrelevant failures.

## Risks
- A too-broad skip can hide locale-independent regressions.
- A missing skip can make no-localization configurations fail for expected reasons.

## Test/Build Signals
- successful compilation is the main local signal
- Directive gates: none recorded in the source.
- Passing means successful compile and, for `.pass.cpp`, normal execution with all assertions satisfied.
