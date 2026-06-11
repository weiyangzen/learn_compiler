# Research: sources/llvm-project/clang/test/Frontend/warning-mapping-3.c

Source group: `group-005824-9066a5b0410c`
Grouped report: `Docs/researches/groups/group-005824-9066a5b0410c_research.md`

## `sources/llvm-project/clang/test/Frontend/warning-mapping-3.c`
Purpose: verifies `-Wfatal-errors` turns a promoted warning into a fatal diagnostic and stops after one. It uses FileCheck rather than `-verify` because fatal mode short-circuits normal verifier assumptions.
