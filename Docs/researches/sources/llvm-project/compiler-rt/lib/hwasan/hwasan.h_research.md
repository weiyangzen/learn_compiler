# Research: sources/llvm-project/compiler-rt/lib/hwasan/hwasan.h

## Purpose
This private HWASan header defines the core tag model, pointer tagging helpers, runtime lifecycle declarations, allocator API declarations, stack-trace helper macros, access metadata, and interceptor-specific setjmp buffer layout.

## Important APIs/Data Structures
Key constants are `kAddressTagShift`, `kTagBits`, `kTagMask`, `kAddressTagMask`, `kShadowBaseAlignment`, and stack-history record shifts. Key helpers are `InTaggableRegion`, `GetTagFromPointer`, `UntagAddr`, `UntagPtr`, and `AddTagToPointer`. The `AccessInfo` struct carries address, size, access kind, and recoverability. Interceptor builds define `__hw_jmp_buf_struct` and `kHwJmpBufMagic`.

## Control Flow
The header supplies inline pointer transformations used throughout allocation, checking, and reporting. `ENSURE_HWASAN_INITED` guards runtime entry from allocation wrappers by calling `__hwasan_init` when needed.

## Dependencies
It includes HWASan flags, internal interface declarations, memory mapping, sanitizer common headers, stack traces, and UBSan platform detection. It depends on architecture macros to choose the tag layout for x86_64, AArch64, RISC-V, or aliasing mode.

## Integration Points
Nearly every HWASan implementation file includes this header. It links compiler ABI functions to internal runtime functions and provides the shared tag interpretation used by allocator, checks, poisoning, reporting, and platform support.

## Risks
Tag-bit constants are ABI-sensitive. Changing pointer layout, jmp-buffer layout, or stack-history shifts can break compiler instrumentation, assembly interceptors, and existing instrumented binaries. Aliasing mode is explicitly limited to x86_64.

## Test/Build Signals
Architecture builds validate supported tag layouts. Runtime tests around tagging, longjmp, allocation, and access checks indirectly validate the inline helpers and ABI declarations.
