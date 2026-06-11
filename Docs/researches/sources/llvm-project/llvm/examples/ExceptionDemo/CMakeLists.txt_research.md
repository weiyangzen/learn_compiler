# Research: sources/llvm-project/llvm/examples/ExceptionDemo/CMakeLists.txt

Source group: `group-006143-fb7452915471`
Grouped report: `Docs/researches/groups/group-006143-fb7452915471_research.md`

## `sources/llvm-project/llvm/examples/ExceptionDemo/CMakeLists.txt`
Purpose: build definition for the exception-handling/JIT demo. Important configuration: links `Core`, `ExecutionEngine`, `ORCJIT`, `Support`, `Target`, `nativecodegen`; hard-fails if `LLVM_ENABLE_EH` is off; uses `EXPORT_SYMBOLS`. Dependencies: exception-enabled LLVM build and ORC/target support. Integration role: ensures the demo is only built where C++ EH and symbol export semantics needed by the generated runtime are available. Risks: this example is tightly coupled to unwinder/runtime behavior, so build flags matter. Study notes: `EXPORT_SYMBOLS` is important because generated/JITed code needs to resolve helper/runtime functions.
