# Research: sources/llvm-project/libc/cmake/modules/prepare_libc_gpu_build.cmake

**Purpose:** Performs GPU-specific LLVM libc build setup and test capability detection.

**Important APIs/Data Structures:** Defines cache variables `LIBC_GPU_TEST_JOBS`, `LIBC_GPU_TEST_ARCHITECTURE`, and `LIBC_GPU_CODE_OBJECT_VERSION`; sets `LIBC_HERMETIC_TEST_JOB_POOL`, `LIBC_GPU_TESTS_DISABLED`, `LIBC_GPU_TARGET_ARCHITECTURE`, and optionally `LIBC_CUDA_ROOT`.

**Control Flow:** The module first rejects non-GPU targets and non-full builds, warns if the compiler is not the matching Clang version, and sets required compiler flags. It creates a GPU test job pool, probes whether native AMDGPU/NVPTX architecture flags work, disables tests when LLVM backends are not built, chooses a user-specified, native, or disabled GPU test architecture, and for NVPTX looks up the CUDA toolkit while stubbing `CUDA::cudart_static_deps`.

**Dependencies:** Depends on `LIBC_TARGET_OS_IS_GPU`, `LLVM_LIBC_FULL_BUILD`, `LLVM_VERSION_*`, `CMAKE_CXX_COMPILER_*`, AMDGPU/NVPTX architecture variables, `LLVM_TARGETS_TO_BUILD`, `check_cxx_compiler_flag`, and optionally `CUDAToolkit`.

**Integration Points:** Test and hermetic build rules consume the GPU architecture, job pool, CUDA root, and disabled-test flag set here. Entrypoint alias handling also checks `LIBC_GPU_TESTS_DISABLED`.

**Risks:** Compiler-version mismatch is only a warning but can still produce backend-specific build failures. Native GPU detection can be unavailable in CI or cross builds. Missing LLVM backends correctly disables tests, but accidental disabling can hide coverage.

**Test/Build Signals:** GPU CMake configuration validates the fatal guards and detection logic. AMDGPU/NVPTX hermetic test builds validate selected architecture flags, job-pool setup, code object version, and CUDA toolkit discovery.
