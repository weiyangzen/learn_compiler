# Research: sources/gcc/libgomp/plugin/cuda-lib.def

## Purpose
This definition file enumerates the CUDA driver API symbols that libgomp's CUDA/NVPTX-side plugin wrapper expects to resolve. It is not executable logic by itself; instead it drives macro expansion in another translation unit to generate function-pointer declarations, loaders, or wrappers.

## Important APIs/Data Structures
- Macro-driven symbol list entries:
  - `CUDA_ONE_CALL(...)`
  - `CUDA_ONE_CALL_MAYBE_NULL(...)`
- Declared CUDA driver API surface includes:
  - context management such as `cuCtxCreate`, `cuCtxDestroy`, `cuCtxSynchronize`
  - device discovery such as `cuDeviceGet`, `cuDeviceGetCount`, `cuDeviceGetAttribute`
  - module loading and linking such as `cuModuleLoad`, `cuLinkCreate`, `cuLinkAddData`
  - memory operations such as `cuMemAlloc`, `cuMemcpyHtoD`, `cuMemcpyDtoH`, `cuMemsetD8`
  - stream/event operations such as `cuStreamCreate`, `cuEventRecord`
  - optional APIs like `cuDeviceGetUuid`, `cuLinkCreate_v2`, `cuOccupancyMaxPotentialBlockSize`

## Control Flow
1. A consumer includes this file with `CUDA_ONE_CALL` and related macros pre-defined.
2. Each line expands into the consumer's chosen representation, typically dynamic-loader declarations or wrappers.
3. `CUDA_ONE_CALL_MAYBE_NULL` marks symbols that may be absent in older or variant CUDA driver versions, allowing softer resolution behavior.
4. The file itself contains no runtime branching, storage, or execution path beyond the inclusion-time macro expansion.

## Dependencies
- Depends entirely on the including translation unit for meaning.
- Assumes a CUDA driver API integration layer exists elsewhere to define:
  - `CUDA_ONE_CALL`
  - `CUDA_ONE_CALL_MAYBE_NULL`
- The listed symbol names tie this file to NVIDIA's CUDA driver ABI rather than the runtime API.

## Integration Points
- Acts as a single source of truth for the CUDA symbol inventory used by libgomp's CUDA plugin machinery.
- Optional entries encode compatibility boundaries between newer and older CUDA driver releases.
- Any plugin code that loads CUDA via `dlopen`/`dlsym` or generates per-symbol wrappers can reuse this file to avoid hand-maintaining duplicate symbol tables.

## Risks
- Because the file is only a symbol manifest, breakage is deferred to whichever consumer expands it; missing or mismatched macro definitions will fail indirectly.
- Adding, removing, or reclassifying a symbol from required to optional can change runtime compatibility substantially without any local code changes here.
- There is no local type information, so correctness depends on the including unit matching each symbol's true prototype.

## Test/Build Signals
- Build signal comes from successful compilation of consumers that include this file with valid macro definitions.
- Runtime signal comes from successful CUDA plugin initialization and symbol resolution on actual driver installations.
- The presence of `MAYBE_NULL` entries indicates explicit compatibility testing against multiple CUDA versions is relevant.
