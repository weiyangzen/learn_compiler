# Research: sources/llvm-project/flang-rt/lib/quadmath/random.cpp

## Purpose

`random.cpp` exports the REAL(16) `RANDOM_NUMBER` runtime entry.

## Important APIs/Data Structures

`RandomNumber16(const Descriptor &harvest, const char *source, int line)` fills the descriptor using `GenerateReal<CppTypeFor<Real,16>, 113>()`.

## Control Flow

The entry ignores source location for now and delegates to the shared random template, which locks the global generator, assembles enough generator words for 113 bits of precision, scales into `[0,1)`, and stores each descriptor element.

## Dependencies

It depends on `math-entries.h`, `numeric-template-specs.h`, `random-templates.h`, descriptors, and global random state declared elsewhere.

## Integration Points

Lowered REAL(16) harvest calls use this entry while sharing generator state with other RANDOM_NUMBER kinds.

## Risks

The function assumes the descriptor element type matches REAL(16). Generation is serialized by the global random lock and depends on the shared Park-Miller generator sequence.

## Test/Build Signals

Build signals are conditional symbol emission. Tests should cover descriptor traversal, reproducible sequence after seeding, `[0,1)` bounds, and sufficient precision for 113-bit REAL(16).
