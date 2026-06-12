# Research: sources/llvm-project/flang/lib/Semantics/check-cuda.h

## Purpose

Declares CUDA and CUF semantic checking entry points for Flang. The checker validates CUDA device-code restrictions, CUF kernel loops, CUDA data-transfer assignments, OpenACC/device construct depth, and device data in I/O statements.

## Important APIs/data structures

- `CUDAChecker` derives virtually from `BaseChecker`.
- Subprogram `Enter` hooks inspect subroutine, function, and separate module subprogram bodies for device-context restrictions.
- `Enter`/`Leave` hooks for `CUFKernelDoConstruct`, OpenACC constructs, and `DoConstruct` maintain `deviceConstructDepth_`.
- `Enter(const parser::AssignmentStmt &)` and `Enter(const parser::PrintStmt &)` perform host-side CUDA data transfer and I/O checks.
- `CanonicalizeCUDA(parser::Program &)` is a free function that rewrites CUF kernel directives and following `DO` constructs into a canonical parse-tree shape.

## Control flow

The header defines the visitor surface. During semantic walking, entering device-like constructs increments depth and leaving decrements it. Assignment and print checks use that depth plus scope information to distinguish host code from device code.

## Dependencies

The header includes semantic infrastructure and forward-declares parser nodes to reduce include load. It depends on `SemanticsContext` and parser program/subprogram/construct node types.

## Integration points

`CanonicalizeCUDA` is an early parse-tree normalization hook. `CUDAChecker` integrates with semantic traversal after expression analysis has annotated assignments, calls, prints, and loop controls. It also interacts with OpenACC constructs because those can imply device execution.

## Risks

The checker tracks device nesting with a simple integer. Any unmatched visitor enter/leave sequence can make later host/device decisions wrong. OpenACC and `DO CONCURRENT` offload feature gating must remain aligned with parser traversal and language-feature settings.

## Test/build signals

Build signals are successful linkage to `check-cuda.cpp` and parser CUDA/OpenACC node types. Tests should cover CUF kernel canonicalization, device subprogram body restrictions, CUDA data transfers, host arrays in device context, OpenACC depth interaction, `DO CONCURRENT` offload, and device data in I/O.
