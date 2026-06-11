# Research: sources/llvm-project/llvm/lib/ExecutionEngine/Interpreter/ExternalFunctions.cpp

Source group: `group-006331-acd7bed7c8be`
Grouped report: `Docs/researches/groups/group-006331-acd7bed7c8be_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/Interpreter/ExternalFunctions.cpp`
Handles calls to declarations by either dispatching to built-in wrappers (`lle_X_*`) or, when available, libffi-backed raw symbol invocation. Important pieces are the `Functions` cache maps, `lookupFunction`, `ffiTypeFor`/`ffiValueFor`/`ffiInvoke`, and wrappers like `lle_X_printf`, `lle_X_memcpy`, `lle_X_exit`, and `lle_X_atexit`. Integration role: bridges interpreted IR to host libc/runtime behavior and a small interpreter-controlled runtime surface. Risks/study notes: wrapper coverage is narrow and approximate (`printf`/`sprintf` are explicitly rough), libffi support is limited to primitive scalar/pointer types and rejects varargs, thread-safety uses a mutex around caches, and `TheInterpreter` global couples wrapper behavior to a single active interpreter instance.
