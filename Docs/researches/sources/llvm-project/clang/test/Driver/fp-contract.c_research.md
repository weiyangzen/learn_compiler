# Research: sources/llvm-project/clang/test/Driver/fp-contract.c

Source group: `group-005809-9339364a6619`
Grouped report: `Docs/researches/groups/group-005809-9339364a6619_research.md`

## `sources/llvm-project/clang/test/Driver/fp-contract.c`
Exhaustive precedence test for `-ffp-contract=` interacting with `-ffast-math`, `-fno-fast-math`, `-funsafe-math-optimizations`, and their negations. It validates emitted cc1 mode (`fast`, `on`, `off`, `fast-honor-pragmas`) and warning diagnostics like `WARN_FM_*`/`WARN_UM_*`; integration risk is high because floating-point option lattices are order-sensitive and diagnostics are part of the contract.
