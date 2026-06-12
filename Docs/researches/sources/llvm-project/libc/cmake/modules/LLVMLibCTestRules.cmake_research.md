# Research: sources/llvm-project/libc/cmake/modules/LLVMLibCTestRules.cmake

**Purpose:** Defines LLVM libc test rules for unit tests, fuzzers, deprecated integration tests, hermetic tests, combined test creation, and multi-implementation CPU-feature test dispatch.

**Important APIs/Data Structures:** Exposes `_get_common_test_compile_options`, `_get_hermetic_test_compile_options`, `get_object_files_for_test`, `get_link_options`, `create_libc_unittest`, `add_libc_unittest`, `add_libc_fuzzer`, `add_integration_test`, `add_libc_hermetic`, `add_libc_test`, and `add_libc_multi_impl_test`. It caches dependency closure metadata through `OBJECT_FILES_FOR_TESTS`, `SKIPPED_LIST_FOR_TESTS`, and `CHECK_OBJ_FOR_TESTS` target properties.

**Control Flow:** Compile-option helpers merge default, config, arch, warning, and hermetic/GPU options. `get_object_files_for_test` recursively walks dependency `DEPS`, resolves aliases, skips missing or unavailable entrypoints, and collects raw internal object files. Unit tests build an executable and optionally a run target. Hermetic/integration tests first package dependency objects into a private static libc archive, link without the system libc/startup objects as appropriate, emit optional `.params` sidecars for lit, and add suite/build dependencies.

**Dependencies:** Depends on object and entrypoint target metadata from object rules, `LIBC_TARGET_OS`, GPU architecture variables, compiler feature variables, `LibcTest`/`LibcHermeticTestSupport` support libraries, startup targets, optional MPFR/GMP, cross-compiling emulator variables, and global test suite targets.

**Integration Points:** This module turns implementation targets into runnable validation artifacts. It bridges target entrypoint lists, startup objects, GPU loaders, lit parameter files, and suite aggregation targets such as `libc-unit-tests`, `libc-hermetic-tests`, and `libc-fuzzer`.

**Risks:** Recursive object collection is metadata-sensitive; missing `TARGET_TYPE`, `DEPS`, or raw object properties can produce incomplete links or skipped tests. GPU/NVPTX/AMDGPU link flags are specialized and can fail when architecture or toolkit detection is stale. Hermetic tests deliberately avoid the system libc, so implicit compiler-generated libcalls must be covered by injected memory and support functions.

**Test/Build Signals:** Running or building `libc-unit-tests`, `libc-hermetic-tests`, `libc-integration-tests-build`, fuzzer targets, and multi-implementation tests validates this module. Failures include skipped-entrypoint messages, missing startup targets, unresolved symbols, or bad `.params` lit behavior.
