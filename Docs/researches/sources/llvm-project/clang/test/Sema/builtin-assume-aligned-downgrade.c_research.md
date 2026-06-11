# Research: sources/llvm-project/clang/test/Sema/builtin-assume-aligned-downgrade.c

Source group: `group-006050-66f91380c3d0`
Grouped report: `Docs/researches/groups/group-006050-66f91380c3d0_research.md`

## `sources/llvm-project/clang/test/Sema/builtin-assume-aligned-downgrade.c`
Purpose: regression test that non-pointer first arguments to `__builtin_assume_aligned` remain hard errors even under relaxed conversion warnings. Symbols `a`, `b`, `y` cover integer inputs. Integration role: prevents diagnostic downgrading on a safety-critical builtin precondition.
