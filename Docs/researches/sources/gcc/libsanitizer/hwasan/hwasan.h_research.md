# Research: sources/gcc/libsanitizer/hwasan/hwasan.h

## Purpose
`hwasan.h` is the private umbrella header for the runtime. It defines the tag encoding model, inline pointer/tag helpers, key runtime declarations, stack-trace helper macros, and the interceptor-specific jump-buffer ABI used by the longjmp wrappers.

## Important APIs/Data Structures
Core constants are `kAddressTagShift`, `kTagBits`, `kTagMask`, `kAddressTagMask`, `kShadowBaseAlignment`, and the frame-record constants. Core inline APIs are `InTaggableRegion`, `GetTagFromPointer`, `UntagAddr`, `UntagPtr`, and `AddTagToPointer`. Important declarations include allocator entry points such as `hwasan_malloc`, lifecycle functions like `InitializeOsSupport`, `InitThreads`, and `InstallAtExitHandler`, plus the `AccessInfo` struct used for mismatch reporting. Under interceptor builds it also defines `__hw_jmp_buf_struct`, `__hw_jmp_buf`, `__hw_sigjmp_buf`, and `kHwJmpBufMagic`.

## Control Flow
The header’s flow is mostly compile-time selection. It chooses a tag layout based on alias mode or architecture, exposes runtime interfaces within `namespace __hwasan`, and conditionally enables the longjmp ABI pieces only when interceptors are compiled in. The `ENSURE_HWASAN_INITED` macro provides an inline emergency startup path for allocation wrappers and other runtime entry points.

## Dependencies
It depends on `hwasan_flags.h`, `hwasan_interface_internal.h`, `hwasan_mapping.h`, `sanitizer_common` definitions, and UBSan platform macros.

## Integration Points
Almost every HWASan translation unit includes this file. Compiler-generated code depends on the pointer/tag ABI declared here, allocator/reporting code depends on the helper macros, and interceptor code depends on the custom jump-buffer layout.

## Risks
This header is ABI-sensitive. Changes to tag bit placement, `AccessInfo`, or the jump-buffer layout would affect compiler instrumentation, platform signal decoding, and setjmp/longjmp interception. The architecture-specific constants must stay synchronized with kernel ABI expectations and codegen.

## Test/Build Signals
Signals include the architecture `#error` branches, `HWASAN_WITH_INTERCEPTORS` and `HWASAN_REPLACE_OPERATORS_NEW_AND_DELETE` toggles, and the `ENSURE_HWASAN_INITED` startup guard. Successful builds on each target implicitly validate the compile-time tag-layout selection.
