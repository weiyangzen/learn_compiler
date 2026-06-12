# Research: sources/gcc/libgfortran/m4/minval1s.m4

## Purpose
- Generates character `MINVAL` with `DIM`, returning the lexicographically smallest string in each reduced section.

## Important APIs/Data Structures
- Uses `ifunction-s2.m4` for character-to-character section reduction.
- Tracks a `const atype_name *retval` per section and initializes masked empty results with byte value `255`.
- Relies on `compare_fcn` for ordering.

## Control Flow
- The unmasked section reducer starts with the first string and updates when a smaller one appears.
- The masked reducer first finds the first true element, then continues comparing only selected elements.
- If no element is selected, the destination stays filled with the maximal byte sentinel.

## Dependencies
- Depends on `ifunction-s2.m4`, `iparm.m4`, and character comparison helpers from the template layer.
- Uses libgfortran descriptor/runtime services through the shared section framework.

## Integration Points
- Generates `generated/minval1_*_s*.c` outputs.
- Mirrors `maxval1s.m4` with inverted comparison and different empty-result initialization.

## Risks
- Byte-255 destination initialization is a storage-level sentinel that assumes character kind semantics compatible with that pattern.
- The masked two-phase scan remains easy to regress if the template contract changes.

## Test/Build Signals
- Dimension-reduced character minima with no selected mask elements are the most revealing test cases.
- Build success confirms character result-copying templates and per-kind guards remain functional.
