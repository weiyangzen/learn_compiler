# Research: sources/llvm-project/llvm/lib/Support/CodeGenCoverage.cpp

Source group: `group-006385-95b9accc4521`
Grouped report: `Docs/researches/groups/group-006385-95b9accc4521_research.md`

## `sources/llvm-project/llvm/lib/Support/CodeGenCoverage.cpp`
- Purpose: tracks covered codegen rule IDs, parses serialized coverage blobs, and emits per-process coverage files.
- Important symbols/config: `setCovered`, `isCovered`, `covered`, `parse`, `emit`, `reset`; file format is repeated blocks of `backend-name\0`, `uint64_t rule IDs`, terminated by `~0ull`.
- Dependencies: endian helpers, filesystem, memory buffers, `SmartMutex`, `Process::getProcessId`, `ToolOutputFile`.
- Integration role: lets LLVM backends record which codegen rules fired and merge/report them offline.
- Risks: serialized rule IDs use native endianness and have minimal framing, so the format is host-specific and brittle if consumed cross-platform. `emit()` only serializes when prefix and coverage data are non-empty.
- Study notes: intra-process writes are mutex-protected; inter-process collisions are avoided by suffixing the output filename with the PID.
