# Research: sources/llvm-project/libc/cmake/modules/LLVMLibCTargetNameUtils.cmake

**Purpose:** Provides naming helpers that turn local libc target names and relative dependency names into fully qualified CMake target names.

**Important APIs/Data Structures:** Exposes `get_fq_target_name`, `is_relative_target_name`, `get_fq_dep_name`, and `get_fq_deps_list`. Fully qualified names are generated as `libc.<relative-source-dir>.<local-name>` using the path from `LIBC_SOURCE_DIR` to `CMAKE_CURRENT_SOURCE_DIR`.

**Control Flow:** `get_fq_target_name` computes a relative path and replaces `/` with `.`. `is_relative_target_name` checks whether a dependency starts with `.`. `get_fq_dep_name` expands relative names through the current directory context and leaves already-qualified names unchanged. `get_fq_deps_list` maps that conversion over each dependency.

**Dependencies:** Depends on `LIBC_SOURCE_DIR` and `CMAKE_CURRENT_SOURCE_DIR`. It uses only built-in CMake string and file commands.

**Integration Points:** Nearly every libc rule in this group uses these functions before creating targets or resolving dependencies. Relative dependency syntax is part of the local CMake authoring contract.

**Risks:** Target identity is path-sensitive. Moving a CMakeLists directory or changing `LIBC_SOURCE_DIR` changes generated target names. The relative-name detector treats only names whose first character is `.` as relative.

**Test/Build Signals:** Configure-time failures from missing dependencies, duplicated targets, or unresolved relative names usually point back to these naming utilities or their callers.
