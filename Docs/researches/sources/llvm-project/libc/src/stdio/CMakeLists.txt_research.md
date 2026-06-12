# Research: sources/llvm-project/libc/src/stdio/CMakeLists.txt

## Purpose
This top-level stdio CMake file selects target-specific or generic stdio entrypoint implementations and wires shared stdio helpers into the LLVM libc build. It is the integration hub for common entrypoints such as `asprintf`, `sprintf`, `flockfile`, `fopencookie`, and platform aliases.

## Important APIs/Data Structures
- Defines `add_stdio_entrypoint_object(name)` to alias an OS-specific target when present, otherwise a generic target.
- Adds target OS and generic subdirectories.
- Defines entrypoint objects for file locking, cookie streams, buffer configuration, string printf/scanf, and vararg printf families.
- Uses source-list variables such as `asprintf_srcs` and `printf_srcs` to append modular implementations when `LIBC_CONF_PRINTF_MODULAR` is set.

## Control Flow
Configuration first loads the target OS subdirectory when it exists, then always loads generic implementations. It optionally sets `LIBC_COPT_STDIO_USE_SYSTEM_FILE` for non-full builds, declares shared entrypoints, descends into `printf_core` and `scanf_core`, and finally creates aliases for platform-owned operations such as `remove`, `rename`, and `fdopen`.

## Dependencies
The file depends on LLVM libc CMake macros including `add_entrypoint_object`, `libc_add_definition`, and target naming conventions under `libc.src.stdio.<os>`. Many targets depend on `__support`, `printf_core`, `scanf_core`, errno, and FILE type headers.

## Integration Points
This is the build-level bridge between public stdio headers and generic, Linux, baremetal, or GPU implementations. It also forwards feature flags from libc configuration into compilation options used by printf and file abstractions.

## Risks
Alias resolution is target-name sensitive; missing OS targets may silently fall back to generic implementations, while forced aliases for `remove`, `rename`, and `fdopen` assume the target OS directory provides them. Modular printf changes object composition and must stay synchronized with declarations for `__*_modular` symbols.

## Test/Build Signals
A useful signal is successful CMake generation for full, overlay, modular-printf, and non-modular configurations. Link tests should verify every selected stdio entrypoint resolves to exactly one implementation for each supported target OS.
