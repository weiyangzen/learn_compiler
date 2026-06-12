# Research: sources/gcc/libsanitizer/asan/asan_interceptors_vfork.S

## Purpose
Provides the assembly-level `vfork` interception shim for Linux architectures where ASan needs a specialized wrapper. The implementation itself is outsourced to sanitizer-common architecture includes, and this file selects and wires those stubs into ASan naming.

## Important APIs/data structures
- `COMMON_INTERCEPTOR_SPILL_AREA` mapped to `__asan_extra_spill_area`.
- `COMMON_INTERCEPTOR_HANDLE_VFORK` mapped to `__asan_handle_vfork`.
- Included arch-specific `.inc.S` files for AArch64, ARM, i386, LoongArch64, RISC-V64, and x86_64.
- `NO_EXEC_STACK_DIRECTIVE` to keep the stack non-executable.

## Control flow
At assembly include time, each selected sanitizer-common stub emits a `vfork` wrapper that preserves register spill state and calls back into `__asan_handle_vfork` after the low-level transition. The file itself contains no standalone instruction sequence beyond macro bindings and the final non-exec-stack directive.

## Dependencies
- `sanitizer_common/sanitizer_asm.h`.
- Multiple arch-specific `sanitizer_common_interceptors_vfork_*.inc.S` sources.
- Runtime symbol `__asan_handle_vfork`, declared in `asan_interface_internal.h`.

## Integration points
- Used only when `ASAN_INTERCEPT_VFORK` is enabled by `asan_interceptors.h`.
- Connects assembly trampoline code to the higher-level ASan runtime cleanup performed around `vfork`.
- Sits below the C++ interceptor layer because `vfork` needs ABI-accurate assembly handling.

## Risks
- Architecture-specific assembly is fragile: register-save conventions or libc ABI changes can break the wrapper.
- The file is Linux-only and gated at preprocess time, so unsupported architectures silently omit this path.
- Debugging failures here is harder because the logic is distributed across included assembly fragments.

## Test/build signals
- Successful assembly on supported Linux targets is the first build signal.
- Runtime validation depends on `vfork` sanitizer tests hitting child/parent stack-state transitions.
- `NO_EXEC_STACK_DIRECTIVE` is a security/build hygiene signal that toolchains should preserve.
