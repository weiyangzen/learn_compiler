# Research: sources/llvm-project/llvm/lib/ExecutionEngine/Orc/InProcessMemoryAccess.cpp

Source group: `group-006335-7e775b2e22d8`
Grouped report: `Docs/researches/groups/group-006335-7e775b2e22d8_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/InProcessMemoryAccess.cpp`
Implements `MemoryAccess` by directly reading/writing addresses inside the current process, with async APIs that complete immediately. It covers scalar writes/reads (`UInt8/16/32/64`, pointers), buffer transfers, and null-terminated string reads; `writePointersAsync` branches on `IsArch64Bit` to choose 32- vs 64-bit stores. Integration role is executor memory I/O for in-process EPC setups; the obvious risk is that this layer performs raw dereferences/memcpy with no protection, validation, or synchronization, so all safety comes from higher layers.
