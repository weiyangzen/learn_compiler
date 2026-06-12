# Research: sources/llvm-project/compiler-rt/lib/dfsan/dfsan.h

## Purpose
`dfsan.h` is the private umbrella header for the DFSan runtime. It mirrors key public DFSan interface declarations, defines internal label/origin address helpers, and declares allocator, initialization, and memory-transfer services used across the runtime.

## Important APIs/Data Structures
- `dfsan_label` is an 8-bit taint label and `dfsan_origin` is a 32-bit origin id.
- Public C declarations cover label mutation, label reads, label union, argument TLS clearing, thread-local state clearing, origin reads, and shadow/origin memory transfer.
- `shadow_for()` maps an application pointer to its label shadow byte through `MEM_TO_SHADOW`.
- `origin_for()` maps an application pointer to the aligned 4-byte origin slot through `MEM_TO_ORIGIN`.
- Runtime declarations include `dfsan_inited`, `dfsan_init_is_running`, `initialize_interceptors()`, `dfsan_copy_memory()`, allocator entry points, and `dfsan_init()`.

## Control Flow
This header does not execute control flow itself. It establishes inline mapping helpers and shared declarations so runtime components can convert app memory to shadow/origin memory, call allocation wrappers, and coordinate initialization without including the public sanitizer interface directly.

## Dependencies
- Includes `sanitizer_common/sanitizer_internal_defs.h` for sanitizer integer types and attributes.
- Includes `dfsan_platform.h` for the architecture-specific shadow/origin mapping macros.
- Depends on `dfsan.cpp` to define most public and private runtime functions declared here.
- Depends on `dfsan_allocator.cpp` to implement allocation wrappers and `dfsan_interceptors.cpp` to call `initialize_interceptors()`.

## Integration Points
- Used by nearly every DFSan runtime source file in this group.
- The inline memory mapping helpers are the canonical integration point between normal application addresses and DFSan metadata.
- The C declarations are consumed by custom wrappers in `dfsan_custom.cpp` and interceptors in `dfsan_interceptors.cpp`.
- The template overload `dfsan_set_label(dfsan_label, T&)` offers a small C++ convenience for labeling complete objects inside runtime code.

## Risks
- The local copies of public interface declarations must stay compatible with `include/sanitizer/dfsan_interface.h`.
- Incorrect `origin_for()` alignment would desynchronize origin stores from the compiler/runtime expectation that origins are shared per 4-byte application block.
- Any change to `dfsan_label` width affects shadow memory size, ABI, and label union behavior.

## Test/Build Signals
- Compile errors here usually fan out across the whole DFSan runtime because this is the central private header.
- Tests that call public DFSan APIs or exercise libc wrappers indirectly validate these declarations and address helpers.
- Platform mapping failures will usually surface in `dfsan.cpp` initialization, but the root contract is exposed through this header's inline helpers.
