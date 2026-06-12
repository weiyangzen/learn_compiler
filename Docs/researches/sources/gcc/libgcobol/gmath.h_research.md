# Research: sources/gcc/libgcobol/gmath.h

## Purpose
`gmath.h` currently serves as a placeholder header for the arithmetic runtime implementation in `gmath.cc`. Its main purpose is structural: it provides a guarded include point and an `extern "C"` block so the implementation can include a stable header even though no public declarations are currently exposed there.

## Important APIs and Data Structures
- The file defines only the include guard `GMATH_H_`.
- It opens and closes an empty `extern "C"` block, signaling that any future declarations are expected to use C linkage for runtime interoperability.
- There are no function prototypes, constants, typedefs, or data structures in the file as it stands.

## Control Flow
- There is no executable control flow in this header.
- Its only effective behavior is preprocessor-level: prevent multiple inclusion and establish a linkage namespace for future declarations.

## Dependencies
- The header is self-contained. It does not include any other headers and does not require any type definitions to parse.
- Its usefulness depends on consumers already knowing the runtime signatures from elsewhere, because this header itself does not publish them.

## Integration Points
- `gmath.cc` includes this header, so the file is part of the arithmetic runtime’s build surface even though it contributes no declarations.
- The empty `extern "C"` block implies intended integration with parser-generated or runtime-facing C ABI symbols, but the actual exported functions are declared only in the implementation file today.
- In practice, external code cannot rely on this header alone to call the arithmetic runtime APIs.

## Risks
- The biggest risk is header/implementation drift by omission: `gmath.cc` exports many runtime entry points, but `gmath.h` does not document or declare any of them.
- Because no prototypes exist here, callers must depend on another header, duplicated declarations, or local knowledge of signatures. That weakens compile-time checking and makes refactors harder.
- The header gives the appearance of a public contract without actually defining one, which can mislead maintainers about where the arithmetic ABI is supposed to live.

## Test and Build Signals
- The file should compile trivially in any translation unit because it is effectively empty aside from the guard and linkage block.
- Its presence in the source tree is a build-organization signal more than a functional one: the arithmetic subsystem already reserves a header boundary even if that boundary is not populated yet.
- The lack of declarations is itself a maintenance signal. Any build failures around arithmetic symbol mismatches will not be caught through this header.
