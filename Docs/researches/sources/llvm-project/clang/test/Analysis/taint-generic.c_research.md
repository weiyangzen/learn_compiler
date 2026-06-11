# Research: sources/llvm-project/clang/test/Analysis/taint-generic.c

Source group: `group-005048-01612712b5eb`
Grouped report: `Docs/researches/groups/group-005048-01612712b5eb_research.md`

## `sources/llvm-project/clang/test/Analysis/taint-generic.c`
Purpose: the main C regression corpus for GenericTaintChecker, TaintedDiv, ArrayBound, and config-driven propagation/filter/sink rules. Key configuration is in RUN lines: YAML config selection, VFS overlay for a virtual config path, and negative tests for invalid filenames/YAML/argument numbers. The body covers built-in sources/sinks, string/memory APIs, socket/file/network inputs, exec-family modeling, taint complexity cutoffs, custom configured sources/filters/sinks, and many documented FIXMEs/FNs. Integration role: this is the canonical behavior matrix for taint propagation and diagnostic policy; risks include false positives suppression decisions (`strlen`, `malloc` sizes), pointer-indirection limits, and symbol-complexity thresholds that intentionally stop traversal.
