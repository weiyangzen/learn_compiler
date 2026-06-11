# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUPreloadKernelArguments.cpp

Source group: `group-006439-1da394222029`
Grouped report: `Docs/researches/groups/group-006439-1da394222029_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/AMDGPUPreloadKernelArguments.cpp`
Purpose: IR-level module pass that marks kernel arguments as `inreg` for SGPR preloading and can clone kernels to append preloaded hidden arguments into the signature.

Important symbols/configuration:
- CLI flags: `amdgpu-kernarg-preload-count` and `amdgpu-kernarg-preload`.
- `PreloadKernelArgInfo` computes free user SGPR budget using `GCNUserSGPRUsageInfo`.
- Explicit args are walked in ABI layout order; preloading stops on incompatible attrs (`byref`, `nest`, already-hidden), aggregates, SGPR budget exhaustion, or preload-count exhaustion.
- Hidden arg support:
  - enumerated hidden args with fixed offsets/sizes/names
  - scans `amdgcn_implicitarg_ptr` users for simple constant-offset loads
  - `cloneFunctionWithPreloadImplicitArgs` appends hidden args to the function type, marks them `inreg` and `"amdgpu-hidden-argument"`, rewires uses, then schedules old function deletion.

Dependencies/integration:
- Uses IR DataLayout, value tracking (`GetPointerBaseWithConstantOffset`), AMDGPU target machine/subtarget, and intrinsic lookup.
- Legacy and new PM module pass wrappers both call shared `markKernelArgsAsInreg`.

Risks:
- Hidden-arg preloading only handles simple direct/GEP load patterns and simple loads.
- Function cloning rewrites signature and RAUW’s the original function; this is invasive and depends on attribute/metadata copying being sufficient.
- Explicit preloading is sequential from the start of kernarg layout; unused leading args may still get preloaded to reach later hidden args.
- The pass breaks on aggregates rather than partially handling them.

Study notes:
- There are two layers here: explicit args are handled by attribute marking; hidden args may require signature cloning because they are not normal source-level parameters.
- The final erase loop removes original functions only after all cloning/rewrites are done.
