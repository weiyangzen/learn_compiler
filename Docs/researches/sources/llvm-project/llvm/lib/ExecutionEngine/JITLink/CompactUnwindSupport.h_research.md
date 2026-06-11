# Research: sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/CompactUnwindSupport.h

Source group: `group-006331-acd7bed7c8be`
Grouped report: `Docs/researches/groups/group-006331-acd7bed7c8be_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/CompactUnwindSupport.h`
Defines compact-unwind support utilities: the generic splitter declaration, CRTP `CompactUnwindTraits`, and the large `CompactUnwindManager` template that prepares records for pruning, synthesizes `__unwind_info`, merges compatible records, and writes encoded output. Important fields are record layout constants, `CompactUnwindRecord`, personality tracking, LSDA counting, second-level page sizing, and base-symbol creation via `__jitlink$libunwind_dso_base`. Integration role: this is the architecture-parameterized engine for Mach-O compact unwind processing inside JITLink. Risks/study notes: it enforces several format limits (max 4 personalities, 32-bit deltas), assumes prior `__eh_frame` processing, and contains a few typoed error strings but more importantly many structural invariants that fail hard if record edges/encodings are unexpected.
