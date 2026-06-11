# Research: sources/llvm-project/llvm/lib/ExecutionEngine/OProfileJIT/OProfileJITEventListener.cpp

Source group: `group-006333-b422aeded87a`
Grouped report: `Docs/researches/groups/group-006333-b422aeded87a_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/OProfileJIT/OProfileJITEventListener.cpp`
Implements a `JITEventListener` that reports JITed code and line tables to OProfile using `OProfileWrapper`. Important flow is `notifyObjectLoaded`: obtain a debug object from `LoadedObjectInfo`, build a `DWARFContext`, iterate function symbols via `computeSymbolSizes`, call `op_write_native_code`, then emit line info with `op_write_debug_line_info`; `notifyFreeingObject` unloads prior registrations. Dependencies include DWARF debug info, object symbol utilities, `RuntimeDyld`, and the C API wrapper entrypoint `LLVMCreateOProfileJITEventListener`. Risks/study notes: errors from symbol/name/address lookup are mostly skipped silently, line info filenames are taken from the first line-table entry for all entries, and allocated `debug_line_info` buffers are not obviously freed in this visible code.
