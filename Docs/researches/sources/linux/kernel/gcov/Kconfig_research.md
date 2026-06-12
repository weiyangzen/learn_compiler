# Research: sources/linux/kernel/gcov/Kconfig

## Purpose
This Kconfig fragment defines configuration switches for gcov-based kernel profiling and optional whole-kernel coverage instrumentation.

## Important APIs/Data Structures
- `GCOV_KERNEL` enables kernel gcov profiling. It depends on `DEBUG_FS` and either instrumentation opt-out support or architecture compatibility, selects `CONSTRUCTORS`, and defaults to disabled.
- `ARCH_HAS_GCOV_PROFILE_ALL` is an architecture capability flag defaulting to `n`.
- `GCOV_PROFILE_ALL` enables profiling for the entire kernel when supported, depending on `GCOV_KERNEL`, `ARCH_HAS_GCOV_PROFILE_ALL`, and not `COMPILE_TEST`.

## Control Flow
There is no runtime control flow. The configuration controls whether gcov support is compiled, whether compiler profiling constructors are available, and whether instrumentation is applied globally or selectively through Makefile variables.

## Dependencies
The options depend on debugfs for exposing profiling data, compiler support for profiling function attributes or architecture opt-out compatibility, architecture declaration for full-kernel profiling, and kbuild variables such as `GCOV_PROFILE` and `GCOV_PROFILE_<file>.o`.

## Integration Points
- `kernel/gcov/Makefile` builds compiler-specific support when `GCOV_KERNEL` is selected by the parent build.
- Individual Makefiles can opt files or directories in or out using the documented `GCOV_PROFILE` variables.
- Users retrieve coverage data through debugfs after mounting it.

## Risks
- Whole-kernel profiling increases image size and runtime overhead.
- Instrumenting objects not linked into the kernel image can cause linker errors, which is why exclusions are documented.
- Compiler and architecture mismatches around profiling attributes can make instrumentation unsafe or unavailable.

## Test/Build Signals
- Build signals include successful configurations with `GCOV_KERNEL=y`, GCC-specific and Clang-specific compiler paths, and architecture support for `GCOV_PROFILE_ALL`.
- Runtime signals include debugfs coverage files appearing and coverage counters updating under workload.
