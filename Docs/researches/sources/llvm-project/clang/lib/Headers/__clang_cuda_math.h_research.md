# Research: sources/llvm-project/clang/lib/Headers/__clang_cuda_math.h

Source group: `group-004921-3d395e0388f0`
Grouped report: `Docs/researches/groups/group-004921-3d395e0388f0_research.md`

## `sources/llvm-project/clang/lib/Headers/__clang_cuda_math.h`
- Purpose: maps standard device math names (`sin`, `powf`, `nearbyint`, etc.) onto libdevice and selected builtins, replacing CUDA’s removed or unsuitable wrappers.
- Key configuration macros: `__CLANG_GPU_DISABLE_MATH_WRAPPERS` disables the whole overlay; `__FAST_OR_SLOW` chooses between fast and precise libdevice variants based on `__CLANG_GPU_APPROX_TRANSCENDENTALS__`; `__DEVICE__`/`__DEVICE_VOID__` adapt for CUDA vs OpenMP and pre-C++14 constexpr restrictions.
- Important behavior: most functions are one-line wrappers to `__nv_*`; fast paths are used for `cosf`, `log2f`, `logf`, `sinf`, `sincosf`, and `fdividef` under fast-math conditions.
- Notable correctness choices: `rint`/`rintf` intentionally use Clang builtins because `__nv_rint*` is called out as buggy; `nearbyint*` also uses builtins; `scalbln*` clamps `long` exponents against `INT_MAX/INT_MIN`.
- ABI/platform branches: `labs`, `lrint`, and related functions choose 32-bit or 64-bit conversion helpers based on LP64/Win64; OpenMP uses constexpr-capable signatures where possible.
- Integration role: this is the user-facing device `<math.h>/<cmath>` overlay included from the runtime wrapper after libdevice declarations are established.
- Risks/study notes: math semantics change under fast-math macros; disabling wrappers leaves libcalls to link-time resolution; wrappers assume libdevice availability and correct preinclude ordering from the runtime wrapper.
