# Research: sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/DWARFRecordSectionSplitter.cpp

Source group: `group-006331-acd7bed7c8be`
Grouped report: `Docs/researches/groups/group-006331-acd7bed7c8be_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/DWARFRecordSectionSplitter.cpp`
Splits variable-length DWARF/CFI record sections into one block per record. `DWARFRecordSectionSplitter::operator()` prebuilds per-block split caches, then `processBlock` walks record lengths using `BinaryStreamReader`, handling both 32-bit and extended `0xffffffff` lengths before calling `LinkGraph::splitBlock`. Integration role: preparatory normalization for later eh-frame processing passes that assume one record per block. Risks/study notes: zero-fill blocks are rejected, malformed/truncated record lengths surface as stream errors, and correctness depends on section content already being raw DWARF-style concatenated records.
