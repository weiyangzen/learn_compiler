# Research: sources/llvm-project/clang/lib/Headers/__clang_cuda_texture_intrinsics.h

Source group: `group-004921-3d395e0388f0`
Grouped report: `Docs/researches/groups/group-004921-3d395e0388f0_research.md`

## `sources/llvm-project/clang/lib/Headers/__clang_cuda_texture_intrinsics.h`
- Purpose: implements NVCC’s unusual built-in `__nv_tex_surf_handler` entirely in-header, translating texture/surface helper calls from CUDA headers into device-side inline PTX.
- Dispatch design: `__nv_tex_surf_handler` macro hashes the first string-literal opcode into a template tag (`__Tag<...>`), then dispatches through `__cuda_tex::__tex_fetch` to either texture fetch or surface read/write paths.
- Important infrastructure: constexpr helpers `__tex_len`, `__tex_hash_map`, `__tex_op_hash`; type traits `__TypeInfoT`/`__convert` for mapping destination vector widths; many macro generators (`__IMPL_S*`, `__SURF_READ*`, `__SURF_WRITE*`) instantiate large PTX wrapper families.
- Coverage: defines a broad matrix of `tex.*`, `tex.grad.*`, `tex.level.*`, sparse texture forms, `tld4` gather variants, plus surface `suld`/`sust` operations for 1D/2D/3D/layered/cubemap objects and many scalar/vector data types.
- Version/arch behavior: sparse texture support is only emitted for `__CUDA_ARCH__ >= 600`; legacy `texture<>`-reference conversion helpers exist only for `CUDA_VERSION < 12000`; functions live in an anonymous namespace to avoid RDC ODR collisions.
- Integration role: included first by the runtime wrapper before CUDA texture headers so those headers can call `__nv_tex_surf_handler` as if NVCC had provided it.
- Risks/study notes: this file is macro-heavy and tightly coupled to exact CUDA opcode spelling; the perfect-hash trick self-validates only if all known op strings remain collision-free. Several `switch (__comp)` dispatchers for gather variants have no visible default path, so invalid component indices would be undefined.
