# Research: sources/llvm-project/clang/test/Driver/print-target-triple.c

Source group: `group-005817-92a09475cf86`
Grouped report: `Docs/researches/groups/group-005817-92a09475cf86_research.md`

## `sources/llvm-project/clang/test/Driver/print-target-triple.c`
Purpose: verifies `-print-target-triple` canonicalizes and prints the full target triple. Important detail is that `x86_64-linux-gnu` becomes `x86_64-unknown-linux-gnu`. Integration role: guards a basic driver introspection path and canonical triple normalization. Risk/study note: simple but ABI-relevant because toolchain lookup keys often use this canonicalized form.
