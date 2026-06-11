# Research: sources/llvm-project/llvm/lib/Target/BPF/BPFSelectionDAGInfo.cpp

Source group: `group-006494-f88cd6d60e69`
Grouped report: `Docs/researches/groups/group-006494-f88cd6d60e69_research.md`

## `sources/llvm-project/llvm/lib/Target/BPF/BPFSelectionDAGInfo.cpp`
Implements `BPFSelectionDAGInfo`, currently specialized only for target memcpy emission. `EmitTargetCodeForMemcpy` accepts only constant-size copies, estimates store count from size/alignment, enforces the same threshold as `getCommonMaxStoresPerMemFunc()`, and returns a `BPFISD::MEMCPY` node when eligible. This is the target-side hook used when generic memcpy expansion is deferred or disabled. Risk is straightforward: only a narrow, constant-size subset is handled here.
