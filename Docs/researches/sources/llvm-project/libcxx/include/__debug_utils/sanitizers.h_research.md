# Research: sources/llvm-project/libcxx/include/__debug_utils/sanitizers.h

## Purpose
This header centralizes libc++ AddressSanitizer container annotation policy and provides internal wrappers for contiguous and double-ended contiguous container poisoning updates.

## Important APIs/Data Structures
It defines `_LIBCPP_ENABLE_ASAN_CONTAINER_CHECKS`, optional `_LIBCPP_HAS_ASAN_CONTAINER_ANNOTATIONS_FOR_ALL_ALLOCATORS`, customization trait `__asan_annotate_container_with_allocator<_Alloc>`, and functions `__annotate_contiguous_container` and `__annotate_double_ended_contiguous_container`.

## Control Flow
Preprocessor logic enables checks only under address sanitizer unless the user disables container overflow checks. It rejects configurations where libc++ was built with ASan annotations but the consuming compile disables them. Runtime wrappers become no-ops when disabled; when enabled they call sanitizer C ABI hooks if allocator policy allows and storage is non-null.

## Dependencies
It depends on `<__config>`, integral constants, constant-evaluation detection, and sanitizer runtime functions such as `__sanitizer_annotate_contiguous_container`.

## Integration Points
Containers such as `vector`, `deque`, and separately built components like `string` use these hooks to keep ASan shadow memory aligned with logical size/capacity.

## Risks
Mismatched library/user ASan settings can create invalid configurations. Custom allocators may need to specialize the trait to avoid poisoning memory they manage specially.

## Test/Build Signals
Build matrix should include ASan on/off, `__SANITIZER_DISABLE_CONTAINER_OVERFLOW__`, `_LIBCPP_INSTRUMENTED_WITH_ASAN`, custom allocator opt-out, and constexpr no-op behavior.
