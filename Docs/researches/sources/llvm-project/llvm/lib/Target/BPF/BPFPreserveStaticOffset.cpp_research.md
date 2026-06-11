# Research: sources/llvm-project/llvm/lib/Target/BPF/BPFPreserveStaticOffset.cpp

Source group: `group-006494-f88cd6d60e69`
Grouped report: `Docs/researches/groups/group-006494-f88cd6d60e69_research.md`

## `sources/llvm-project/llvm/lib/Target/BPF/BPFPreserveStaticOffset.cpp`
This is a major verifier-driven IR transformation that rewrites `llvm.preserve.static.offset`-marked GEP/load/store chains into BPF-specific intrinsics preserving static offsets across optimization. It supports both conversion (`makeGEPAndLoad`/`Store`) and reverse reconstruction (`reconstructLoad`/`Store`), folds GEP chains either as struct-index chains or as byte-offset `i8` GEPs, and recursively traverses uses from marker calls to replace eligible load/store endpoints. Important controls are `AllowPartial`, diagnostics for non-constant access chains, and explicit removal of related preserve-access intrinsics after rewriting. Study notes: this pass is central to keeping BPF verifier-visible context accesses intact despite mid-end transforms, and its recursive chain rewriting is one of the more delicate IR-side pieces in this subset.
