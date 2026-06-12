# Research: sources/gcc/libgfortran/mk-srk-inc.sh

## Purpose
- Generates a Fortran include fragment describing supported real kinds and their `precision`, `range`, and `radix` values.

## Important APIs/Data Structures
- Accepts `real_kinds` and a `compile` command.
- Emits a parameter `c` and a `real_info` array constructor with one entry per supported kind.
- Uses temporary Fortran programs to test each candidate real kind.

## Control Flow
- Validates arguments, compiles each probe, records successful kinds, then prints the formatted Fortran parameter block.

## Dependencies
- Depends on the provided Fortran compiler and ordinary shell utilities.
- Assumes a compatible `real_info` type exists where the include is consumed.

## Integration Points
- Supplies generated include data for libgfortran’s runtime/configuration kind tables.
- Pairs with `mk-sik-inc.sh` to cover the integer and real kind families.

## Risks
- The script assumes the input kind list is already ordered and meaningful for the target compiler.
- Errors can surface late when the generated include is compiled rather than during shell execution.

## Test/Build Signals
- Successful emission and downstream compilation of the `real_info` block are the key signals.
- Cross-target coverage matters because supported real kinds differ significantly by architecture and ABI.
