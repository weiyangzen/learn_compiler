# Research: sources/icecream/services/job.cpp

## Purpose
`job.cpp` implements `CompileJob` behavior: classifying arguments, deriving aggregate flag bits, and defaulting target platform metadata for remote compilation requests.

## Important APIs/Data Structures
- `CompileJob::flags()` filters `ArgumentsList` entries by `Argument_Type`.
- `localFlags()`, `remoteFlags()`, `restFlags()`, `nonLocalFlags()`, and `allFlags()` expose different argument partitions.
- `setTargetPlatform()` uses `determine_platform()` to initialize the default remote target.
- `argumentFlags()` folds command-line arguments into coarse feature bits such as `Flag_g`, `Flag_g3`, `Flag_O`, `Flag_O2`, and `Flag_Ol2`.

## Control Flow
- All flag-extraction methods iterate the stored `m_flags` list and select entries by type.
- `argumentFlags()` scans arguments left to right and lets later `-g` or `-O` style flags overwrite earlier coarse state.
- The no-argument `setTargetPlatform()` is the constructor path that captures the local platform string.

## Dependencies
- `job.h` declarations.
- `platform.h` for `determine_platform()`.
- `exitcode.h` and `logging.h` are included but not materially used in the listed implementation.

## Integration Points
- `comm.cpp` serializes `CompileJob` fields inside `CompileFileMsg`.
- Any scheduling logic can use `argumentFlags()` as a lightweight summary of debug and optimization level.

## Risks
- `argumentFlags()` only understands a narrow subset of compiler flags, so it is a heuristic summary rather than a full parser.
- `arg.at(0)` assumes non-empty strings; malformed empty arguments would throw.
- The coarse optimization flag `Flag_Ol2` groups many cases together, reducing precision for policy decisions.

## Test/Build Signals
- No direct tests are listed, but `comm.cpp` and many wrappers depend on these semantics being stable.
- Build success requires `determine_platform()` from `platform.cpp` to link correctly.
