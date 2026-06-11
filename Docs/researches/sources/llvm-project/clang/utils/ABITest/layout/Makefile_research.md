# Research: sources/llvm-project/clang/utils/ABITest/layout/Makefile

Source group: `group-006132-abd5d79d45ac`
Grouped report: `Docs/researches/groups/group-006132-abd5d79d45ac_research.md`

## `sources/llvm-project/clang/utils/ABITest/layout/Makefile`
Purpose: generates and compares structure-layout tests across reference/compiler-under-test binaries.
Important symbols/configuration: `ABITESTGEN := ../ABITestGen.py`, `TESTARGS := --max-args 0 --test-layout`, `COUNT := 1000`, `TIMEOUT := 5`, compiler triplet `CC`, `X_COMPILER`, `Y_COMPILER`, and architecture flags.
Dependencies/integration: emitted `test.%.c` files are compiled three ways (`ref`, `x`, `y`), executed, diffed, and reported; this is the concrete consumer of generated layout probes.
Risks/study notes: the architecture selection is currently hardcoded by `ifeq (0, 0)` to `-m32`; `TIMEOUT` is defined but unused in the visible rules.
