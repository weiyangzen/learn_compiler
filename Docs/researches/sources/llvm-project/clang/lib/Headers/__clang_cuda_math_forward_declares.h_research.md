# Research: sources/llvm-project/clang/lib/Headers/__clang_cuda_math_forward_declares.h

Source group: `group-004921-3d395e0388f0`
Grouped report: `Docs/researches/groups/group-004921-3d395e0388f0_research.md`

## `sources/llvm-project/clang/lib/Headers/__clang_cuda_math_forward_declares.h`
- Purpose: forward-declares many `__device__` math overloads before `<cmath>` so standard-library `constexpr` functions do not become implicit host+device overloads and block Clang’s CUDA-specific versions.
- Core mechanism: `__DEVICE__` is a `static __inline__` device declaration macro; the file declares overloads for integer, float, double, and some bool-returning classification helpers.
- Important namespace work: after global declarations, it re-exports them into the exact `std` namespace flavor selected by libc++ or libstdc++ (`_LIBCPP_BEGIN_NAMESPACE_STD`, `_GLIBCXX_BEGIN_NAMESPACE_VERSION`).
- Visible gaps/notes: explicitly omits `nexttoward`; comments note lack of `llround(double)` and a fake MSVC-only `long double fma` forward declaration needed for STL expectations.
- Integration role: included at the very top of `__clang_cuda_runtime_wrapper.h` before `<cmath>` and CUDA headers, making it a preventative compatibility layer rather than an implementation header.
- Dependencies: requires CUDA or HIP mode, and relies on standard-library namespace macros if present.
- Risks/study notes: namespace/macro mismatches with unexpected stdlib layouts would break overload pickup; because these are `static` forward declarations, consistency with later definitions matters.
