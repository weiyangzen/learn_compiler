# Research: sources/llvm-project/clang/utils/ABITest/ABITestGen.py

Source group: `group-006132-abd5d79d45ac`
Grouped report: `Docs/researches/groups/group-006132-abd5d79d45ac_research.md`

## `sources/llvm-project/clang/utils/ABITest/ABITestGen.py`
Purpose: generates ABI comparison C code, optional headers/tests/drivers, and structure-layout probes from enumerated type/function spaces.
Important symbols/configuration: `TypePrinter` emits declarations, functions, layout tests, randomized value arrays, and driver `main`; CLI options control generation mode, counts, seeds, type families, vector/bit-field specs, recursion depth, and output splitting.
Dependencies/integration: imports `Enumeration` and `TypeGen` to enumerate countable type spaces, then emits source consumed by the ABITest makefiles and summarization scripts.
Risks/study notes: several size assumptions are marked `FIXME` (`long`, `void*`), recursion can overflow and is handled by skipping, and test data generation uses randomness for composites, so reproducibility depends on seed handling.
