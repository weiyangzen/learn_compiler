# Research: sources/llvm-project/clang/test/OpenMP/nvptx_target_requires_unified_shared_memory.cpp

Source group: `group-005885-98d95aec1b75`
Grouped report: `Docs/researches/groups/group-005885-98d95aec1b75_research.md`

## `sources/llvm-project/clang/test/OpenMP/nvptx_target_requires_unified_shared_memory.cpp`
- Purpose: checks host/device code generation for `#pragma omp requires unified_shared_memory` combined with `declare target link(var)` and `declare target to(to_var)`.
- Important symbols/config: globals `var` and `to_var`, `bar(int)`, host-side offload entry records, exact host map-size/map-type arrays, and device-side weak pointer globals used to access linked/to variables. The file contains duplicated RUN/comment blocks, including an OpenMP 4.5 path and a default-version path.
- Dependencies: Clang offload-entry emission, host `__tgt_target_kernel` launch ABI, and device-side global-pointer indirection for NVPTX OpenMP. The checks focus on the generated metadata/entry tables rather than runtime execution.
- Integration role: validates that under unified shared memory, the host records `declare target` globals as pointer-based offload entries and the device expects them via weak pointer globals, while ordinary target arguments (`n`, `sum`) are still packed into the kernel launch mapping.
- Risks: the host checks are brittle because they pin exact map-type integers and offload-entry layouts. The duplicated RUN blocks suggest this test also serves compatibility coverage, so future cleanup could accidentally alter intended coverage.
- Study notes: visible IR distinguishes `link` and `to` via separate pointer globals and offload-entry flags. On device, the important observable pattern is loading a pointer global first and then dereferencing it, rather than materializing a separate device copy of the variable.
