# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_redefine_builtins.h

## Purpose
This header forces compiler-emitted memory builtins such as `memcpy`, `memmove`, and `memset` to resolve to sanitizer-internal implementations. It exists to stop optimized sanitizer runtime code from accidentally calling into libc in places where libcalls are unsafe or undesired.

## Important APIs/Data Structures
There are no runtime data structures. The critical mechanism is the assembler `.set` remapping of builtin symbol names to `__sanitizer_internal_*` implementations, plus the C++ `std::array`/`std::vector`-style poison-pill aliases used to break incorrect inclusion in files that use the C++ standard library.

## Control Flow
At preprocess time the file checks platform and toolchain conditions, then emits symbol aliasing assembly on supported non-Windows, non-AIX, non-Apple GCC/Clang builds. In C++ mode, unless explicitly allowed, it introduces fake `std` names so common STL usage fails to compile and highlights misuse.

## Dependencies
It depends on `HAVE_AS_SYM_ASSIGN`, toolchain support for inline assembler, and caller discipline through `SANITIZER_COMMON_NO_REDEFINE_BUILTINS` / `SANITIZER_COMMON_REDEFINE_BUILTINS_IN_STD`.

## Integration Points
Low-level runtime source files can include this header to guarantee they stay within sanitizer-provided libc shims. The C++ guard integrates with build hygiene by pushing developers away from using it in STL-heavy translation units.

## Risks
The redirection is deliberately invasive and can trigger ODR or ABI trouble if used in the wrong translation unit. Platform exclusions show that the technique is not portable, so adding a new target requires careful linker/toolchain validation.

## Test/Build Signals
The most visible signal is compile-time failure when the header is included alongside common standard-library names. Correct builds on supported platforms should link against `__sanitizer_internal_mem*` rather than libc symbols.
