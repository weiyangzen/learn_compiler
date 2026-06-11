# Research: sources/llvm-project/clang/test/Analysis/live-stmts.cpp

Source group: `group-005042-8bcd702b37d3`
Grouped report: `Docs/researches/groups/group-005042-8bcd702b37d3_research.md`

## `sources/llvm-project/clang/test/Analysis/live-stmts.cpp`
- Purpose: validates `debug.DumpLiveExprs` output and liveness propagation across CFG blocks, branches, loops, lambdas, and logical/ternary expressions.
- Key configuration: dump piped to FileCheck.
- Important symbols: `testThatDumperWorks`, loop-body expression tests, `test_lambda_refcapture`, and `logicalOpInTernary`.
- Dependencies: FileCheck comments define expected live expressions per block.
- Integration role: guards CFG liveness implementation against over-propagating expressions across blocks and against mishandling short-circuit operators.
- Risks/study notes: several tests are pure “empty live set” regressions; failure often means stale expressions are leaking between CFG blocks.
