# Research: sources/llvm-project/clang/test/Index/inline-assembly.c

Source group: `group-005830-76f4619c8f1c`
Grouped report: `Docs/researches/groups/group-005830-76f4619c8f1c_research.md`

## `sources/llvm-project/clang/test/Index/inline-assembly.c`
Inline-assembly extraction test using two asm blocks. The first checks target-independent template/operand formatting with named operands and `volatile`; the second checks a valid x86-style template, input/output constraints tied to `tmp`, and clobber collection. Integration is `c-index-test -test-inline-assembly` coverage for asm template rewriting and operand-to-expression mapping.
