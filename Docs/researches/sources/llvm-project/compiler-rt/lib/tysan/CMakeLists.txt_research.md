# Research: sources/llvm-project/compiler-rt/lib/tysan/CMakeLists.txt

## Purpose
This CMake file builds the TypeSanitizer runtime libraries and object libraries.

## Important APIs/data structures
It defines `TYSAN_SOURCES`, `TYSAN_HEADERS`, common/dynamic C flags, dynamic definitions, `RTTysan_dynamic`, the `tysan` compiler-rt component, and platform-specific `clang_rt.tysan` runtimes.

## Control flow
The file configures include paths, disables RTTI, optionally adds `-ffreestanding`, creates dynamic object libraries, registers the component, then branches for Apple versus non-Apple runtime construction. Apple builds shared and static runtimes from object libraries; other platforms build static runtimes per supported architecture.

## Dependencies
It depends on compiler-rt CMake helpers, sanitizer common object libraries, interception, sanitizer common symbolizer, UBSan objects, and `TYSAN_SUPPORTED_ARCH`.

## Integration points
The produced TySan runtime is used by Clang's `-fsanitize=type` flow and by lit substitutions in `tysan/lit.cfg`.

## Risks
The Apple static runtime references `RTTysan_static`, `TYSAN_CFLAGS`, and common definitions, so target/variable consistency matters. Runtime object library composition must include interceptors and symbolizer support for reports and allocation hooks.

## Test/build signals
CMake generation should create `tysan` and `clang_rt.tysan` targets for supported architectures. Link failures usually indicate missing sanitizer common/interception object libraries.
