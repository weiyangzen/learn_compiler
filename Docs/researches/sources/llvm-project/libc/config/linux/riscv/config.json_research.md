# Research: sources/llvm-project/libc/config/linux/riscv/config.json

## Purpose
Overrides string implementation choices for Linux RISC-V LLVM libc.

## Important APIs/data structures
The JSON sets both `LIBC_CONF_STRING_LENGTH_IMPL` and `LIBC_CONF_FIND_FIRST_CHARACTER_IMPL` to `element`.

## Control flow
No runtime flow exists; configuration tooling reads the static values.

## Dependencies
Depends on the LLVM libc config parser and the element-wise string helper implementations.

## Integration points
Applies to RISC-V Linux builds and overrides generic Linux string defaults.

## Risks
Element-wise string operations are portable but may reduce performance versus word/vector implementations. Missing inheritance semantics could matter for unmentioned options.

## Test/build signals
RISC-V string unit tests and generated configuration output should show element implementations selected.
