# Research: sources/llvm-project/llvm/include/llvm/CodeGen/MachineInstrBundleIterator.h

Source group: `group-006176-5512f4f27b7d`
Grouped report: `Docs/researches/groups/group-006176-5512f4f27b7d_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineInstrBundleIterator.h`
- Purpose: defines a bidirectional iterator that skips bundled interior instructions so clients walk top-level bundle heads only.
- Important symbols: `MachineInstrBundleIteratorTraits` specializes forward/reverse and const/non-const ilist iterator types; `MachineInstrBundleIteratorHelper` implements bundle-boundary logic; `MachineInstrBundleIterator` wraps an ilist iterator and overloads comparisons against raw ilist iterators, pointers, and references.
- Dependencies: built on `simple_ilist`/`ilist` iterator APIs and `MachineInstr` bundling predicates.
- Integration role: provides the canonical iteration abstraction for `MachineBasicBlock` bundle-aware traversal without every client reimplementing skip logic.
- Risks: constructors assert that the initial instruction is not bundled-with-pred, so callers must normalize to bundle begin first; reverse/forward conversion semantics intentionally mirror `std::reverse_iterator` and are easy to misuse at range boundaries.
- Study notes: compare its behavior with `getBundleStart/getBundleEnd` from `MachineInstrBundle.h`; note the distinction between “same node” reverse conversion and “same range” explicit conversion.
