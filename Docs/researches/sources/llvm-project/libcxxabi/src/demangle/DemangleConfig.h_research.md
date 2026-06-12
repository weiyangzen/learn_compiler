# Research: sources/llvm-project/libcxxabi/src/demangle/DemangleConfig.h

## Purpose

`DemangleConfig.h` supplies the local configuration layer used by libc++abi's copy of the LLVM demangler. It defines feature-detection fallbacks, attribute macros, assertion/logging hooks, namespace macros, and ABI visibility behavior so demangler sources can build both inside libc++abi and in LLVM-like environments.

## Important APIs/Data Structures

- Header guard `LIBCXXABI_DEMANGLE_DEMANGLE_CONFIG_H`.
- `_LIBCPP_VERBOSE_ABORT(...)`: defaults to `__abort_message(__VA_ARGS__)` and includes `../abort_message.h` before libc++ headers can depend on the macro.
- `_LIBCPP_LOG_HARDENING_FAILURE(message)`: defaults to discarding observe-mode hardening messages.
- `snprintf` compatibility macro for MSVC versions before 1900.
- Feature fallback macros: `__has_feature`, `__has_cpp_attribute`, `__has_attribute`, and `__has_builtin`.
- `DEMANGLE_GNUC_PREREQ`: compiler-version predicate for GCC-like compilers.
- `DEMANGLE_ATTRIBUTE_USED`, `DEMANGLE_UNREACHABLE`, `DEMANGLE_ATTRIBUTE_NOINLINE`, `DEMANGLE_DUMP_METHOD`, and `DEMANGLE_FALLTHROUGH`: portable compiler annotation macros.
- `DEMANGLE_ASSERT(__expr, __msg)`: defaults to `assert((__expr) && (__msg))`.
- `DEMANGLE_NAMESPACE_BEGIN` and `DEMANGLE_NAMESPACE_END`: place demangler implementation in an anonymous namespace containing `itanium_demangle`.
- `DEMANGLE_ABI`: empty for libc++abi, unlike LLVM's copy where it can carry visibility.

## Control Flow

This header has no runtime control flow. Its behavior is compile-time conditional preprocessing.

The file first establishes abort/logging hooks for libc++ hardening integration, then includes `<version>`. It defines missing compiler feature probes, computes GCC feature availability, and maps demangler annotations to compiler-supported attributes or empty fallbacks.

`DEMANGLE_FALLTHROUGH` uses a tiered preference: standard `[[fallthrough]]` for C++17-capable contexts, then GNU and Clang scoped attributes, then an empty macro for unsupported or old C-mode cases.

## Dependencies

- `../abort_message.h` is included when `_LIBCPP_VERBOSE_ABORT` is not already defined.
- `<version>` must be included after `_LIBCPP_VERBOSE_ABORT` is defined because libc++ headers may consult it.
- `<cassert>` is included when `DEMANGLE_ASSERT` is not provided by the including environment.
- Compiler predefined macros such as `_MSC_VER`, `__GNUC__`, `__GNUC_MINOR__`, `__GNUC_PATCHLEVEL__`, `NDEBUG`, and `__cplusplus` drive feature selection.

## Integration Points

The demangler implementation includes this file to abstract differences between libc++abi's in-tree copy and LLVM's demangle library. The empty `DEMANGLE_ABI` indicates that libc++abi does not export demangler internals through that macro.

The `_LIBCPP_VERBOSE_ABORT` and `_LIBCPP_LOG_HARDENING_FAILURE` definitions integrate with libc++ hardening modes while respecting libc++abi's lack of a log-and-continue hardening facility.

The namespace macros keep demangler internals local by placing them in an anonymous namespace with nested `itanium_demangle`, reducing symbol exposure in libc++abi.

## Risks

- The include order around `_LIBCPP_VERBOSE_ABORT` matters; defining it after libc++ headers could select inconsistent hardening behavior.
- Attribute detection must work in C, old C++, MSVC, Clang, and GCC-like compilers; incorrect feature probes can cause compile failures or lost diagnostics.
- `DEMANGLE_NAMESPACE_BEGIN` uses an anonymous namespace, so changing it can alter linkage and symbol visibility.
- `_LIBCPP_LOG_HARDENING_FAILURE` intentionally drops messages, which may hide observe-mode hardening diagnostics in libc++abi builds.
- Divergence from LLVM's original demangle config can create porting friction when syncing demangler code.

## Test/Build Signals

Build signals include compiling the demangler under Clang, GCC, MSVC, old C++ standards, C++17-or-newer fallthrough support, and release/debug modes with and without `NDEBUG`.

Configuration tests should verify that downstream builds can override `_LIBCPP_VERBOSE_ABORT`, `_LIBCPP_LOG_HARDENING_FAILURE`, and `DEMANGLE_ASSERT` before including this header.

Demangler unit tests indirectly validate this header by exercising code paths that use `DEMANGLE_ASSERT`, `DEMANGLE_UNREACHABLE`, `DEMANGLE_FALLTHROUGH`, and dump-method attributes.
