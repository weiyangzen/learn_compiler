# Research: sources/llvm-project/llvm/lib/ExecutionEngine/GDBRegistrationListener.cpp

Source group: `group-006330-cde423891235`
Grouped report: `Docs/researches/groups/group-006330-cde423891235_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/GDBRegistrationListener.cpp`
- Purpose: registers JIT-loaded object files with debuggers via the GDB JIT interface.
- Important symbols: `jit_descriptor`, `jit_code_entry`, `NotifyDebugger`, `GDBJITRegistrationListener::notifyObjectLoaded`, `notifyFreeingObject`, `deregisterObjectInternal`, `JITEventListener::createGDBRegistrationListener`.
- Dependencies/configuration: depends on `JITEventListener`, `ObjectFile`, `LoadedObjectInfo`, `DenseMap`, and global symbols `__jit_debug_descriptor` / `__jit_debug_register_code` provided elsewhere.
- Integration role: debugger integration hook for classic execution-engine JITs; maintains linked-list state expected by GDB and stores debug object ownership in `ObjectBufferMap`.
- Risks: correctness depends on global shared state and strict locking around descriptor/list manipulation. It assumes debug objects returned by `LoadedObjectInfo::getObjectForDebug` remain valid as long as owned here.
- Study notes: the listener is a process-wide singleton specifically because the GDB registration ABI is global. Registration and deregistration operate by mutating a doubly linked list that mirrors `gdb/jit.h`.
