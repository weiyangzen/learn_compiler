# Research: sources/llvm-project/clang/test/Driver/arm-abi.c

Source group: `group-005804-93a01b56ec26`
Grouped report: `Docs/researches/groups/group-005804-93a01b56ec26_research.md`

## `sources/llvm-project/clang/test/Driver/arm-abi.c`
Purpose: documents default ARM ABI selection across environments (AAPCS, APCS-GNU, AAPCS-Linux), explicit `-mabi=` override behavior, and the fact that `-mabi` is accepted but unused for assembler inputs. Integration role: core driver policy coverage for target ABI inference. Study note: this is a good compact map of environment-to-ABI defaults visible at `-cc1 -target-abi`.
