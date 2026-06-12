# Research: sources/linux/security/ipe/digest.h
## Purpose
This header defines IPE digest metadata and declares digest helper functions.

## Important APIs/Data Structures
- `struct digest_info` carries algorithm name, digest pointer, and length.
- Declares parse, free, audit, and evaluation helpers for digest-backed policy properties.

## Control Flow
No executable control flow is present.

## Dependencies
The header depends on Linux types and audit structures, and includes `policy.h` for subsystem context.

## Integration Points
Policy parsing, evaluation, hooks, and audit code share this digest representation for dm-verity and fs-verity properties.

## Risks
The struct stores pointers rather than embedded data, so ownership conventions must be respected. `ipe_digest_free()` should be used for parser-allocated values and hook-copied runtime values.

## Test/Build Signals
Build coverage for parser/evaluator users validates the declarations. Runtime signals come from digest property parsing and matching.
