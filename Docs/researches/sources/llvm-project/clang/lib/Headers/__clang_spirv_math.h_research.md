# Research: sources/llvm-project/clang/lib/Headers/__clang_spirv_math.h

Source group: `group-004922-04012e84cbe1`
Grouped report: `Docs/researches/groups/group-004922-04012e84cbe1_research.md`

## `sources/llvm-project/clang/lib/Headers/__clang_spirv_math.h`
- Purpose: provides SPIR-V/OpenMP SPIR-V device-side implementations of standard math APIs and CUDA-like intrinsics on top of `__spirv_ocl_*` entry points.
- Important symbols/config: `__DEVICE__`, `__CLANG_GPU_DISABLE_MATH_WRAPPERS`, intrinsic wrappers (`__fadd_*`, `__dadd_*`, `__saturatef`, `__sincosf`), full float/double math API surface, and local mantissa parsers for `nan`/`nanf`.
- Dependencies/integration: depends on `__spirv_ocl_*` and `__spirv_Is*` declarations; uses Clang builtins for signbit and some rounding; OpenMP SPIR-V gets `constexpr`/`nothrow` flavored wrappers instead of `__device__`.
- Risks/study notes: rounded-operation wrappers are approximated by applying `floor/ceil/trunc/rint` after arithmetic, which is not equivalent to true IEEE directed rounding for all intermediate cases; some functions are synthesized rather than delegated (`erfcx`, `norm*`, `powi`, `rcbrt`, `sincospi`), so precision and performance differ from native libdevice support; `rhypot` visibly returns `hypot`, not reciprocal hypot, which is a likely semantic hazard.
