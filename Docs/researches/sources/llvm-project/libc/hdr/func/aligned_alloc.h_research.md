# Research: sources/llvm-project/libc/hdr/func/aligned_alloc.h

## Purpose
This function proxy header declares the public `aligned_alloc` allocation API for llvm-libc full builds and delegates to the stdlib overlay in overlay builds.

## Important APIs/Data Structures
Important declarations or callable symbols include `aligned_alloc`. It uses C linkage markers and `__NOEXCEPT` when declaring the full-build prototype.

## Control Flow
The preprocessor selects full-build mode to include required type/common headers and emit the prototype inside `__BEGIN_C_DECLS`/`__END_C_DECLS`; otherwise it includes `hdr/stdlib_overlay.h` so the host header supplies the declaration.

## Dependencies
Direct includes are `hdr/types/size_t.h`, `include/__llvm-libc-common.h`, `hdr/stdlib_overlay.h`. The common dependency pattern is `hdr/types/size_t.h` plus `include/__llvm-libc-common.h` for full-build declarations.

## Integration Points
These small proxy headers allow implementation or generated public headers to include one allocator declaration without committing to full-build or overlay mode at the call site.

## Risks
Prototype drift is ABI-sensitive for allocation functions. Overlay mode depends on the host `stdlib.h` declaration, while full-build mode must provide exactly the llvm-libc declaration expected by generated headers.

## Test/Build Signals
Compilation in both modes validates the include path. ABI and header tests should confirm return types, argument types, C linkage, and noexcept annotation where expected.
