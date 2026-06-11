# Research: sources/llvm-project/clang/lib/Headers/__clang_cuda_intrinsics.h

Source group: `group-004921-3d395e0388f0`
Grouped report: `Docs/researches/groups/group-004921-3d395e0388f0_research.md`

## `sources/llvm-project/clang/lib/Headers/__clang_cuda_intrinsics.h`
- Purpose: supplies device intrinsic wrappers Clang wants as builtins or controlled inline PTX instead of CUDA’s stock headers, covering shuffles, sync collectives, cache-qualified loads/stores, `__ldg`, funnel shifts, address-space conversion, reductions, async copy, cluster intrinsics, and vector atomics.
- Key generators: `__MAKE_SHUFFLES` and `__MAKE_SYNC_SHUFFLES` create type-overloaded `__shfl*` / `__shfl*_sync` families for scalar integer/float types and bitcast-based `long long`/`double` support via `memcpy`.
- Version/arch gating: shuffle support is guarded on `__CUDA_ARCH__ >= 300`; `__ldg` and funnel shift on `>= 320`; sync/match intrinsics on CUDA 9+ with extra `>= 700` gating for `__match*`; cp.async/redux on CUDA 11 + `>= 800`; cluster and vector atomics on `>= 900`.
- Important low-level pieces: `__INTRINSIC_LOAD_FAMILY` / `__INTRINSIC_STORE_FAMILY` emit many `ld.global.<mode>` and `st.global.<mode>` wrappers (`ca/cg/cs/cv/lu`, `cg/cs/wb/wt`) using inline PTX and vector element unpacking.
- Dependencies: assumes CUDA vector types (`char2`, `float4`, `dim3`, `uint2`), builtins like `__nvvm_shfl_*`, `__nvvm_ldg_*`, `__nvvm_cp_async_*`, and helper predicates such as `__isShared`.
- Integration role: complements `__clang_cuda_device_functions.h` by exposing optimizer-friendly intrinsics that CUDA headers otherwise define with opaque asm or version-dependent gaps.
- Risks/study notes: many wrappers depend on exact alignment/layout assumptions for vector reinterpretation; inline PTX modes/clobbers must track PTX syntax closely; address-space cast helpers are ABI-sensitive; `__nv_associate_access_property` is explicitly a stub/pass-through.
