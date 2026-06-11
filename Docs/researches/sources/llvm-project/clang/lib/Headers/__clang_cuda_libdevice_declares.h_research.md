# Research: sources/llvm-project/clang/lib/Headers/__clang_cuda_libdevice_declares.h

Source group: `group-004921-3d395e0388f0`
Grouped report: `Docs/researches/groups/group-004921-3d395e0388f0_research.md`

## `sources/llvm-project/clang/lib/Headers/__clang_cuda_libdevice_declares.h`
- Purpose: provides missing declarations for libdevice entrypoints (`__nv_*`) so Clang can call them even when recent CUDA headers omit or hide them.
- Key configuration: `__DEVICE__` becomes `__device__` in CUDA mode, empty inside an OpenMP `begin assumes ext_spmd_amenable no_openmp` region for NVPTX OpenMP compilation.
- Important contents: a large extern "C" declaration surface for scalar math, fast-math variants, conversions, bit operations, vector-like packed ops, and special functions such as Bessel, error, norm, and transcendental routines.
- Version split: the packed vector intrinsics (`__nv_vabs2`, `__nv_vseteq4`, etc.) are only declared for `CUDA_VERSION >= 9000 && < 9020`, matching the implementation split in device wrappers.
- Integration role: foundational ABI contract used by both `__clang_cuda_math.h` and `__clang_cuda_device_functions.h`; without this file, those wrappers would have no visible callee prototypes.
- Dependencies: depends only on CUDA/OpenMP predefines and `CUDA_VERSION`; actual implementations live in libdevice / NVVM runtime, not here.
- Risks/study notes: declaration accuracy is critical because these are external device ABI symbols; any signature drift versus real libdevice would miscompile silently. This file is declaration-only and intentionally carries no fallback logic.
