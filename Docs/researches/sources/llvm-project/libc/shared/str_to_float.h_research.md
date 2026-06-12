# Research: sources/llvm-project/libc/shared/str_to_float.h

## Purpose
Provides a shared namespace forwarding header for string-to-floating conversion utilities so code can include the shared path while reusing the implementation under `src/__support`.

## Important APIs/Data Structures
Exports `ExpandedFloat`, `FloatConvertReturn`, `RoundDirection`, `binary_exp_to_float`, and `decimal_exp_to_float` into `LIBC_NAMESPACE_DECL::shared` via `using` declarations.

## Control Flow
There is no local algorithmic control flow; inclusion resolves the underlying support symbols and re-exports them.

## Dependencies
Includes `libc_common.h` and the corresponding `src/__support/...` implementation header.

## Integration Points
Integration point for shared libc code that should not include implementation headers directly but needs the support API with stable namespace spelling.

## Risks
Risk is namespace/API drift: if the underlying support symbol changes name, namespace, or signature, this forwarding header breaks or silently stops exposing expected APIs.

## Test/Build Signals
Build signal is successful compilation of shared code including this header. Behavioral tests belong to the underlying support conversion/sign implementation.
