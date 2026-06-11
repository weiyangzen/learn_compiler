# Research: sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/RawError.cpp

Source group: `group-006328-9762a491f803`
Grouped report: `Docs/researches/groups/group-006328-9762a491f803_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/RawError.cpp`
- Defines the `std::error_category` backing `raw_error_code` and the `RawError` identity.
- Message mapping covers corruption, missing streams, no-entry, not-writable, invalid TPI hash, and related low-level failures.
- Integration is ubiquitous across reader/writer code for consistent `llvm::Error` wrapping.
