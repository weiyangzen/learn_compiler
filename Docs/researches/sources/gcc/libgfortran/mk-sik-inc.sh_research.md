# Research: sources/gcc/libgfortran/mk-sik-inc.sh

## Purpose
- Generates a Fortran include fragment describing the supported integer kinds and their `range()` values.

## Important APIs/Data Structures
- Takes `int_kinds` and a `compile` command as inputs.
- Emits a parameter `c` and an array constructor of `int_info(kind, range)` entries.
- Uses temporary probe programs to test whether each integer kind compiles.

## Control Flow
- Validates arguments, probes each candidate kind with a small Fortran source, and collects only supported kinds.
- Prints a formatted Fortran declaration block whose size matches the number of successful probes.

## Dependencies
- Depends on the provided Fortran compiler command and basic shell tools.
- Assumes an `int_info` derived type exists at the include site.

## Integration Points
- Feeds generated include content used by libgfortran’s kind metadata tables.
- Works alongside `mk-srk-inc.sh`, which does the same for real kinds.

## Risks
- The script trusts ascending input kind order and does not sort or validate semantic duplicates.
- Formatting is emitted directly with shell `echo`, so quoting or whitespace mistakes would break the generated Fortran include.

## Test/Build Signals
- Successful script output indicates the compiler can accept the probed integer kinds.
- Downstream compilation of the generated include is the real confirmation that the emitted `int_info` table is well-formed.
