# Research: sources/llvm-project/llvm/lib/Target/BPF/BPFSelectionDAGInfo.h

Source group: `group-006494-f88cd6d60e69`
Grouped report: `Docs/researches/groups/group-006494-f88cd6d60e69_research.md`

## `sources/llvm-project/llvm/lib/Target/BPF/BPFSelectionDAGInfo.h`
Declares the BPF SelectionDAG target-info subclass and exposes the shared memcpy-store threshold (`128`). The important API is the override for target memcpy code emission, which connects IR/libcall expansion choices to the `MEMCPY` pseudo pipeline. This header mostly serves as a thin contract for the specialized DAG info object. It is also one of the places where BPF’s “explicit copy instruction sequence” policy is codified.
