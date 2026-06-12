# Research: sources/llvm-project/libc/cmake/modules/LibcParseArguments.cmake

**Purpose:** Centralizes argument parsing for LLVM libc rule wrappers, including mode-specific `_OVERLAY` and `_FULL_BUILD` variants.

**Important APIs/Data Structures:** Defines `LLVM_LIBC_OPTIONAL_ARGS`, `LLVM_LIBC_SINGLE_VALUE_ARGS`, and `LLVM_LIBC_MULTI_VALUE_ARGS`, then derives `_OVERLAY`, `_FULL_BUILD`, and `_COMPLETE` variants. Exposes the `llvm_libc_parse_arguments` and `forward_arguments` macros.

**Control Flow:** At load time, each base argument list is transformed to prefixed overlay and full-build forms. `llvm_libc_parse_arguments` calls CMake `cmake_parse_arguments` with the complete argument surface, then merges either `_FULL_BUILD` or `_OVERLAY` arguments into the base variable set depending on `LLVM_LIBC_FULL_BUILD`. `forward_arguments` reconstructs a normalized argument list for another rule invocation.

**Dependencies:** Depends on `LLVM_LIBC_FULL_BUILD` and CMake list transformation support. It is independent of target definitions.

**Integration Points:** Rule implementations can accept one logical argument schema while letting call sites specialize arguments for overlay or full builds. This keeps public CMake rule calls compact and mode-aware.

**Risks:** Because macros operate in caller scope, variable prefix collisions or unexpected truthiness can leak state. New rule arguments must be added to the correct central list or they will not parse or forward consistently.

**Test/Build Signals:** Configure-time behavior of rules with `_OVERLAY` or `_FULL_BUILD` arguments validates this file. Failures appear as ignored arguments, malformed forwarded calls, or mode-specific sources/dependencies missing from generated targets.
