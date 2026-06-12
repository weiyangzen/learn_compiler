# Research: sources/llvm-project/libc/cmake/modules/LLVMLibCObjectRules.cmake

**Purpose:** Defines the core object and entrypoint build rules for LLVM libc implementation code. It creates internal object libraries, public-packaging object libraries, entrypoint aliases, external entrypoints, and multi-implementation entrypoints keyed by CPU features.

**Important APIs/Data Structures:** Exposes `check_entrypoint_deps`, `create_object_library`, `add_object_library`, `create_entrypoint_object`, `add_entrypoint_object`, `add_entrypoint_external`, and `add_implementation`. Target type constants are `OBJECT_LIBRARY`, `ENTRYPOINT_OBJ`, and `ENTRYPOINT_EXT`. Important target properties include `TARGET_TYPE`, `ENTRYPOINT_NAME`, `IS_ALIAS`, `OBJECT_FILE`, `OBJECT_FILE_RAW`, `OBJECT_FILES`, `DEPS`, `FLAGS`, `SKIPPED`, and `REQUIRE_CPU_FEATURES`.

**Control Flow:** Object libraries parse sources, headers, dependency lists, flags, and optional aliases. Normal object targets add include paths, common compile options, dependency links, and target metadata. Entrypoint objects first check whether their `NAME` is in `TARGET_ENTRYPOINT_NAME_LIST`; unsupported entrypoints become skipped custom targets. Supported entrypoints build both an internal object target and a public-packaging object target with `LIBC_COPT_PUBLIC_PACKAGING`. Aliases wrap one aliasee entrypoint. `add_implementation` creates named implementations and records them in a global property for tests.

**Dependencies:** Depends on common compile option helpers, target-name utilities, `libc.src.__support.macros.config`, `libc.src.__support.common`, linting variables, `TARGET_ENTRYPOINT_NAME_LIST`, GPU flags, and CMake object-library generator expressions.

**Integration Points:** This module is the producer side for library and test rules. Library aggregation reads `OBJECT_FILE` and `TARGET_TYPE`; test rules read `OBJECT_FILE_RAW` and skipped-entrypoint metadata; multi-implementation tests read the global implementation property.

**Risks:** The skipped-entrypoint path is controlled by exact entrypoint names, so mismatched `NAME` values can remove implementations from the build. Public versus internal object selection affects symbol packaging and hermetic tests. Alias targets require exactly one valid entrypoint dependency. GPU-specific `-fno-builtin-*` handling must stay aligned with entrypoints that implement compiler-recognized libcalls.

**Test/Build Signals:** CMake configure checks catch invalid aliases and missing sources. Object compilation validates include paths, flags, and dependencies. Unit/hermetic tests validate that `OBJECT_FILE_RAW`, skipped metadata, and multi-implementation properties are consumable.
