# Research: sources/llvm-project/libc/cmake/modules/LLVMLibCHeaderRules.cmake

**Purpose:** Defines public header build rules for LLVM libc. `add_header` copies checked-in headers into the configured include tree, while `add_gen_header` runs `utils/hdrgen/main.py` to synthesize headers from YAML entrypoint metadata.

**Important APIs/Data Structures:** Exposes `add_header(target_name)` and `add_gen_header(target_name)`. Important target properties are `HEADER_NAME`, `HEADER_FILE_PATH`, `DECLS_FILE_PATH`, and `DEPS`. Generated headers use response files containing `--entry-point=` arguments derived from `TARGET_ENTRYPOINT_NAME_LIST` unless `LLVM_LIBC_ALL_HEADERS` is set.

**Control Flow:** `add_header` parses `HDR`, optional `DEST_HDR`, and `DEPENDS`, computes a path relative to the include source tree, emits a copy command, validates that dependencies are header targets, then wraps the output in `add_header_library`. `add_gen_header` short-circuits to an empty interface target outside full builds unless it is a proxy, validates `GEN_HDR`/`YAML_FILE`, generates a response file and depfile-backed custom command, and attaches the generated file to a header library.

**Dependencies:** Depends on CMake custom commands, `Python3_EXECUTABLE`, `LIBC_SOURCE_DIR`, `LIBC_INCLUDE_DIR`, `LIBC_BUILD_DIR`, `TARGET_ENTRYPOINT_NAME_LIST`, and `add_header_library`. It also assumes `get_fq_target_name` and `get_fq_deps_list` are available.

**Integration Points:** These rules feed public include material into the rest of libc. Object libraries and tests consume the interface header targets, and generated header availability is controlled by platform entrypoint lists.

**Risks:** A bad relative path can copy or generate into the wrong include location. Dependency validation relies on `HEADER_FILE_PATH`; missing target properties cause configure-time failures. Generated-header entrypoint filtering is sensitive to stale target entrypoint lists and response-file generation.

**Test/Build Signals:** Header rule regressions show up during CMake generation, missing include files in compile steps, stale generated headers, or depfile problems when YAML changes. Building any libc target that includes generated public headers exercises this module.
