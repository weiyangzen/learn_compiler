# Research: sources/llvm-project/libc/cmake/modules/LLVMLibCLibraryRules.cmake

**Purpose:** Provides library aggregation rules for LLVM libc: collecting object dependencies, building static entrypoint libraries, building LLVM bitcode entrypoint libraries, and creating header-only interface libraries.

**Important APIs/Data Structures:** Exposes `collect_object_file_deps`, `get_all_object_file_deps`, `add_bitcode_entrypoint_library`, `add_entrypoint_library`, `create_header_library`, and `add_header_library`. Important target metadata includes `TARGET_TYPE`, `DEPS`, `OBJECT_FILES`, `INTERFACE_FLAGS`, `FLAGS`, and the `HDR_LIBRARY_TARGET_TYPE` value `HDR_LIBRARY`.

**Control Flow:** Dependency collection recurses through `OBJECT_LIBRARY` and `ENTRYPOINT_OBJ` targets, resolves entrypoint aliases, treats `ENTRYPOINT_EXT` as direct dependency data, then removes duplicates. Library creation converts collected targets to `$<TARGET_OBJECTS:...>` generator expressions. Header library creation builds an `INTERFACE` target, attaches header sources, adds dependencies, filters internal `.__copied_hdr__` targets out of link libraries, and records interface flags.

**Dependencies:** Depends on target type constants from object rules, target-name utilities, `LIBC_LIBRARY_DIR`, `LIBC_COMPILE_OPTIONS_DEFAULT`, GPU architecture flags, and `add_target_with_flags` from the flag rules.

**Integration Points:** `add_entrypoint_library` packages selected public entrypoint objects into archives. GPU and SPIR-V builds use `add_bitcode_entrypoint_library` to produce relocatable LLVM IR. Header libraries are the common dependency surface used by header copy/generation rules and compile targets.

**Risks:** Recursive dependency traversal can silently omit unexpected target types. Alias handling must preserve the aliasee object target. Bitcode link options differ for SPIR-V versus other targets, so architecture detection affects output format. Filtering copied-header helper targets is necessary to avoid linking non-library custom targets.

**Test/Build Signals:** Static archive creation, bitcode library link steps, and compile targets that consume header libraries validate this file. Failures usually appear as invalid dependency diagnostics, missing object generator expressions, or arch-specific link option errors.
