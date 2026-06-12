# Research: sources/llvm-project/libcxx/include/__cxx03/__memory/auto_ptr.h

## Purpose
Provides the deprecated C++03 `std::auto_ptr` ownership type and conversion helpers retained for source compatibility.

## Important APIs/Data Structures
`auto_ptr<T>`, `auto_ptr_ref<T>`, constructors from raw pointers and other `auto_ptr`s, assignment operators, `release`, `reset`, `get`, dereference operators, and cross-type conversion support are the important APIs.

## Control Flow
`auto_ptr` stores one raw pointer. Copy construction and assignment transfer ownership by calling `release()` on the source, leaving the source null. Destruction deletes the stored pointer, and `reset` deletes the old pointer when replacing it.

## Dependencies
Depends on libc++ configuration and basic utility/type support from the C++03 memory header set.

## Integration Points
Kept for C++03 and legacy APIs, and used by `shared_ptr`/`unique_ptr` compatibility constructors that accept ownership from `auto_ptr` where enabled.

## Risks
Copying mutates the source, which is the core `auto_ptr` hazard and can break generic code expecting value semantics. Array pointers are unsafe because deletion uses scalar `delete`.

## Test/Build Signals
Build signals are availability in C++03 compatibility configurations and deprecation/removal gating in newer modes. Test signals include transfer on copy/assignment, release/reset deletion behavior, null dereference avoidance by users, and smart-pointer interop constructors.
