# Research: sources/llvm-project/clang/utils/ABITest/build.sh

Source group: `group-006132-abd5d79d45ac`
Grouped report: `Docs/researches/groups/group-006132-abd5d79d45ac_research.md`

## `sources/llvm-project/clang/utils/ABITest/build.sh`
Purpose: make-based builder for generated ABI test reports.
Important configuration: fixed `CPUS=2`, invokes `make -j $CPUS -k` on targets `test.0.report` through `test.N.report`.
Integration role: shared execution backend for ABITest wrappers.
Study notes/risk: target expansion uses `seq`; the loop includes both `0` and the provided upper bound.
