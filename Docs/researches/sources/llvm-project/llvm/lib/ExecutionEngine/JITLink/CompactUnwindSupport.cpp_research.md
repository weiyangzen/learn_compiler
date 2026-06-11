# Research: sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/CompactUnwindSupport.cpp

Source group: `group-006331-acd7bed7c8be`
Grouped report: `Docs/researches/groups/group-006331-acd7bed7c8be_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/CompactUnwindSupport.cpp`
Implements block splitting for compact unwind sections. `splitCompactUnwindBlocks` clones the original block list, checks each block size is a multiple of the record size, splits blocks on record boundaries, and adds `KeepAlive` edges from target functions to per-record anonymous symbols. Integration role: it normalizes compact-unwind data into record-granularity blocks so later passes can reason about liveness and rewriting. Risks/study notes: it requires a target edge at offset 0 for every record, rejects external targets, and assumes fixed-size records supplied by the caller traits.
