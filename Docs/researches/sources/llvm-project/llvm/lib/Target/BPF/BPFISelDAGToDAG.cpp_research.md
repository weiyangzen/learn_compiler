# Research: sources/llvm-project/llvm/lib/Target/BPF/BPFISelDAGToDAG.cpp

Source group: `group-006494-f88cd6d60e69`
Grouped report: `Docs/researches/groups/group-006494-f88cd6d60e69_research.md`

## `sources/llvm-project/llvm/lib/Target/BPF/BPFISelDAGToDAG.cpp`
Implements the SelectionDAG-to-machine-instruction selector pass for BPF via `BPFDAGToDAGISel`, plus the legacy pass wrapper. Important custom logic is in `SelectAddr`/`SelectFIAddr` for BPF’s base+16-bit-offset addressing, `Select` for custom `BPFISD::{LOAD_STACK_ARG,STORE_STACK_ARG}` and `FrameIndex`, and `PreprocessISelDAG` for two target-specific DAG rewrites. The load prepass folds reads from constant struct/array globals into immediate constants using `fillGenericConstant` and cached byte vectors in `cs_vals_`; the truncation prepass removes redundant `AND` masks after `bpf_load_{byte,half,word}` intrinsics. Main dependency points are `BPFSubtarget` feature gates like `hasStoreImm()`, generated matcher code from `BPFGenDAGISel.inc`, and LLVM `DataLayout`/endianness APIs; risks are fragile pattern assumptions around constant globals, narrow load legality, and manual iterator/node deletion while mutating the DAG.
