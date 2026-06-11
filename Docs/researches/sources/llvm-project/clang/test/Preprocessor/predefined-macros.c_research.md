# Research: sources/llvm-project/clang/test/Preprocessor/predefined-macros.c

Source group: `group-006028-27ec4e2ae61b`
Grouped report: `Docs/researches/groups/group-006028-27ec4e2ae61b_research.md`

## `sources/llvm-project/clang/test/Preprocessor/predefined-macros.c`
Purpose: targeted regression test for non-arch-specific predefined macro behavior and some architecture-dependent atomic/capability macros. It verifies math-mode macros, integer limit/type macros, OpenCL/OpenCL C++ feature macros, SPIR/SPIR-V/HIP/CUDA macros, and some sync-CAS exposure rules.

Important symbols/configuration: notable checks include MS-style `stdint` macro shapes under `-fms-compatibility`, `__FAST_MATH__`, `__FINITE_MATH_ONLY__`, `__NO_MATH_ERRNO__`, `__GCC_HAVE_SYNC_COMPARE_AND_SWAP_*` for x86/ARM/MIPS, OpenCL version markers like `__OPENCL_C_VERSION__`, C++ for OpenCL markers like `__CL_CPP_VERSION_2021__`, SPIR/SPIR-V target macros, HIP/CUDA macros such as `__HIPCC__`, `__HIP_DEVICE_COMPILE__`, `__CLANG_RDC__`, and `HIP_API_PER_THREAD_DEFAULT_STREAM`.

Dependencies/integration role: sits at the boundary of driver options, language mode, and target selection. It validates macros that downstream headers, user code, and runtime wrappers may branch on.

Risks/study notes: mixes several subsystems in one file, so a failure can come from frontend option plumbing, target info, or GPU-language handling. The OpenCL/HIP/CUDA blocks are particularly useful for understanding which macros are host-only, device-only, or tied to RDC/default-stream options.
