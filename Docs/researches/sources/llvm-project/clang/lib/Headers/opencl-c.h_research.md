# Research: sources/llvm-project/clang/lib/Headers/opencl-c.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/clang/lib/Headers/opencl-c.h`
Chunk count: 4

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/clang/lib/Headers/opencl-c.h/chunk-6ce64ecdbec5-00001-of-00004_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/llvm-project/clang/lib/Headers/opencl-c.h/chunk-6ce64ecdbec5-00002-of-00004_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/llvm-project/clang/lib/Headers/opencl-c.h/chunk-6ce64ecdbec5-00003-of-00004_research.md` |
| 4 | 786432-919809 | `Docs/researches/chunks/sources/llvm-project/clang/lib/Headers/opencl-c.h/chunk-6ce64ecdbec5-00004-of-00004_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-6ce64ecdbec5-00001-of-00004`

## `sources/llvm-project/clang/lib/Headers/opencl-c.h`

This chunk is the beginning of Clang’s OpenCL C builtin function header. It exposes declarations for OpenCL C language builtins, relying on Clang attributes and OpenCL feature macros so user kernels can type-check calls to standard conversion builtins without providing implementations in source.

Purpose:
- Includes `opencl-c-base.h`, which is expected to provide OpenCL scalar/vector typedefs such as `uchar`, `uint`, `float4`, `double16`, version macros, and extension symbols.
- Defines header guard `_OPENCL_H_`.
- Enables or declares selected OpenCL extensions based on language/profile macros:
  - Defines `cl_khr_depth_images` when `__opencl_c_images` is present.
  - Enables `cl_khr_3d_image_writes` for pre-OpenCL 2.0 when available.
  - Emits a begin/end pragma pair for `cl_intel_planar_yuv` under OpenCL C++ or OpenCL C 1.2+ when targeting SPIR/SPIR-V.
- Defines helper attribute macros:
  - `__ovld` = `__attribute__((overloadable))`
  - `__conv` = `__attribute__((convergent))`
  - `__purefn` = `__attribute__((pure))`
  - `__cnfn` = `__attribute__((const))`

Important symbols and patterns:
- The dominant content is explicit conversion builtin declarations from OpenCL C section 6.2.3.
- Functions follow the schema `convert_<dest>[N][_sat][_round](source[N])`.
- Visible destination types include scalar and vector forms of:
  - `char`, `uchar`, `short`, `ushort`, `int`, `uint`, `long`, `ulong`, `float`
  - vector widths `2`, `3`, `4`, `8`, `16`
- Rounding suffixes visible:
  - `_rte`: round to nearest even
  - `_rtz`: round toward zero
  - `_rtp`: round toward positive infinity
  - `_rtn`: round toward negative infinity
- Saturating integer conversions use `_sat` and combinations such as `_sat_rte`.
- Floating-point destination conversions do not use `_sat` in the visible non-double section, matching the OpenCL conversion naming model.
- Double conversions are gated under `#ifdef cl_khr_fp64` and begin with `#pragma OPENCL EXTENSION cl_khr_fp64 : enable`.

Dependencies and integration role:
- This header is part of Clang’s resource headers for compiling OpenCL C/C++ kernels.
- It depends on Clang-specific overload resolution support via `overloadable`.
- It depends on OpenCL target/language predefined macros such as `__OPENCL_C_VERSION__`, `__OPENCL_CPP_VERSION__`, `__SPIR__`, `__SPIRV__`, `CL_VERSION_1_2`, and `CL_VERSION_2_0`.
- The declarations let Sema resolve overloaded builtin conversions by argument type and vector width, while later compiler lowering/runtime builtin handling must provide actual semantics.

Risks:
- The file is highly repetitive and mechanically structured; omissions or mismatched signatures can silently break overload availability for a specific type/width/rounding combination.
- Extension guards are ABI/language-surface sensitive: exposing `double` overloads without `cl_khr_fp64` would make unsupported programs type-check, while hiding them incorrectly would reject valid kernels.
- Attribute correctness matters. `__cnfn` marks conversions as const-like, enabling optimizer assumptions that they depend only on arguments.
- The chunk ends mid-declaration at `convert_double8_rtp(doub`, so the double-vector overload set is incomplete in this view.

Study notes:
- Treat this as declaration surface, not implementation.
- Useful way to read it: destination type outer loop, source type inner loop, then vector width repetition.
- Check generated/header consistency by looking for complete Cartesian coverage across scalar/vector widths and supported source types.
- When modifying, preserve extension gating and overloadable attributes; small signature drift can affect OpenCL source compatibility.

### Chunk 2: `chunk-6ce64ecdbec5-00002-of-00004`

## `sources/llvm-project/clang/lib/Headers/opencl-c.h` Chunk Notes

**Purpose:** This chunk is a large declaration-only portion of Clang’s OpenCL C builtin header. It exposes OpenCL builtins for type conversion, work-item queries, math, integer operations, common/geometric/relational functions, and vector load/store helpers. The header lets OpenCL C source type-check calls to standardized builtins without providing implementations here.

**Important symbols and configuration:**
- Uses OpenCL builtin attributes/macros visible as `__ovld`, `__cnfn`, and `__purefn`, marking overloaded builtins, constant-style functions, and pure load helpers.
- Extension gates:
  - `cl_khr_fp16` enables `half`, `halfN`, half conversion, half math, and half load/store declarations.
  - `cl_khr_fp64` enables `double`, `doubleN`, double math/conversion/load/store declarations.
- Version/feature gates:
  - `__OPENCL_C_VERSION__ >= CL_VERSION_2_0` or `__OPENCL_CPP_VERSION__` enables functions like `get_enqueued_local_size`, linear IDs, and `ctz`.
  - `__OPENCL_C_VERSION__ >= CL_VERSION_1_2` or C++ enables `popcount`.
  - `__opencl_c_generic_address_space` declares generic pointer overloads.
  - `__opencl_c_named_address_space_builtins` declares explicit `__global`, `__local`, and `__private` pointer overloads.

**Major API groups visible:**
- Conversion builtins: many `convert_*`, `convert_*_rte/_rtp/_rtn/_rtz`, and saturated variants, especially for `half` and `double` interop.
- Work-item builtins: `get_work_dim`, `get_global_size`, `get_global_id`, `get_local_size`, `get_local_id`, `get_num_groups`, `get_group_id`, `get_global_offset`.
- Math builtins: `acos`, `asin`, `atan`, `cos`, `sin`, `exp`, `log`, `sqrt`, `pow`, `fma`, `fract`, `frexp`, `modf`, `remquo`, etc., with scalar and vector overloads.
- Approximate math: `half_*` and `native_*` functions for lower-precision or implementation-defined accuracy/range.
- Integer builtins: `abs`, `abs_diff`, `add_sat`, `hadd`, `rhadd`, `clamp`, `clz`, `ctz`, `mad_hi`, `mad_sat`, `mul_hi`, `rotate`, `sub_sat`, `upsample`, `mad24`, `mul24`.
- Common/geometric/relational builtins: `mix`, `step`, `smoothstep`, `sign`, `cross`, `dot`, `distance`, `length`, `normalize`, comparison predicates, `any`, `all`, `bitselect`, `select`.
- Vector memory builtins: `vloadN`, `vstoreN`, `vload_halfN`, `vstore_halfN`, with overloads by element type and address space.

**Dependencies and integration role:**
- Depends on OpenCL scalar/vector typedefs such as `float4`, `int16`, `half8`, `double2`, and address-space qualifiers already defined earlier in the header or compiler environment.
- Acts as Clang’s source-level ABI contract for OpenCL builtins: overload resolution, feature availability, address-space legality, and builtin signatures are encoded here.
- The compiler/runtime must recognize or lower these names appropriately; this file only declares signatures.

**Risks and gotchas:**
- The declarations are highly repetitive; missing one vector width, rounding mode, address space, or extension guard can cause user-visible type-checking gaps.
- Address-space overloads are sensitive: generic pointer declarations and named-address-space declarations are mutually controlled by feature macros.
- Some functions intentionally have undefined or implementation-defined behavior documented in comments, e.g. `clamp` when min > max, `native_*` accuracy/range, `mul24` out-of-range operands, and fast math edge cases.
- Return comparison types vary by operand width: float vectors return `intN`, double vectors return `longN`, and half vectors return `shortN`.
- This chunk begins and ends mid-file, so surrounding macro definitions and later `vstore_half2_...` declarations are not visible here.

### Chunk 3: `chunk-6ce64ecdbec5-00003-of-00004`

## `sources/llvm-project/clang/lib/Headers/opencl-c.h`

**Purpose:** This chunk declares a large portion of Clang’s OpenCL C builtin surface. It is a header of prototypes and feature-gated overload sets, not implementations. It exposes OpenCL vector memory operations, synchronization, async copies, atomics, shuffle functions, image read/write/query builtins, work-group collectives, pipes, device enqueue helpers, and the start of subgroup declarations.

**Important symbols/configuration:** Most functions are overloaded with `__ovld`; side-effect/optimization attributes include `__purefn`, `__cnfn`, and `__conv`. Feature availability is controlled heavily by macros such as `__OPENCL_C_VERSION__`, `__OPENCL_CPP_VERSION__`, `__opencl_c_generic_address_space`, `__opencl_c_named_address_space_builtins`, `__opencl_c_images`, `__IMAGE_SUPPORT__`, `__opencl_c_read_write_images`, `cl_khr_fp16`, `cl_khr_fp64`, `cl_ext_float_atomics`, `cl_khr_gl_msaa_sharing`, `cl_khr_mipmap_image`, and 64-bit atomic extension macros.

**Major builtin groups visible:**
- Half storage/load APIs: `vstore_half*`, `vloada_half*`, `vstorea_half*`, with rounding variants `_rte`, `_rtz`, `_rtp`, `_rtn`, address-space overloads, and optional double-source overloads under `cl_khr_fp64`.
- Synchronization: `barrier`, `work_group_barrier`, `mem_fence`, `read_mem_fence`, `write_mem_fence`, `get_fence`.
- Async memory movement: `async_work_group_copy`, `async_work_group_strided_copy`, `wait_group_events`, and `prefetch` across scalar/vector integer and float types, plus optional half/double overloads.
- Legacy atomics: `atomic_add/sub/xchg/inc/dec/cmpxchg/min/max/and/or/xor` and extension spelling `atom_*`.
- OpenCL 2.0+ atomics: `atomic_init`, `atomic_work_item_fence`, `atomic_fetch_*`, `atomic_store/load/exchange`, compare-exchange, and atomic flags, including explicit `memory_order`/`memory_scope` forms.
- Floating-point atomics under `cl_ext_float_atomics`, split by fp16/fp32/fp64, local/global, load/store, min/max, and add/sub capability macros.
- Vector permutation: exhaustive `shuffle` and `shuffle2` overloads for integer, float, and optionally double/half vector widths 2/4/8/16.
- Image builtins: `read_image*`, `write_image*`, `get_image_*` queries, sampler and sampler-less forms, depth/MSAA/mipmap/read-write/half-image variants.
- Work-group collectives: `work_group_all/any`, `work_group_broadcast`, reductions, and scans for scalar numeric types.
- Device enqueue scaffolding: `ndrange_*`, event helpers, queue helpers, gated by device-enqueue support.

**Dependencies/integration role:** This header depends on OpenCL scalar/vector types, address-space qualifiers, image types, event types, atomic types, memory order/scope enums, and Clang-specific builtin attributes defined elsewhere in the same header or surrounding OpenCL header machinery. It is integrated into Clang’s OpenCL frontend so user kernels can type-check standard builtins as ordinary declarations while lowering/codegen maps them to compiler/runtime builtins.

**Risks/fragility:** The overload matrix is enormous and easy to desynchronize across address spaces, vector widths, OpenCL versions, and extensions. Small signature mistakes can change overload resolution or expose unavailable builtins. The chunk includes comments documenting undefined behavior for barriers, image sampling, image formats, and async-copy convergence; misuse may compile but still be semantically invalid. There is also visible textual noise/typos in comments, including `barrer` and a trailing `wi` inside an `#endif //...` comment; harmless to preprocessing but worth noticing during maintenance.

**Study notes:** Treat this file as API surface and semantic contract, not implementation. When changing declarations, verify the exact OpenCL version/extension gate, address-space variants, and whether generic-address-space overloads should coexist with named-address-space overloads. For atomics, pay special attention to `memory_order`, `memory_scope`, generic vs `__global`/`__local`, and optional 64-bit or floating-point capabilities. For image builtins, access qualifiers and extension guards are central to correctness.

### Chunk 4: `chunk-6ce64ecdbec5-00004-of-00004`

## `sources/llvm-project/clang/lib/Headers/opencl-c.h`

This chunk is the tail of Clang’s OpenCL C builtin header. It declares OpenCL subgroup, vendor extension, bit operation, dot product, clock, and media builtins exposed to OpenCL source when the relevant feature/extension macros are enabled. It is declaration-only: no implementations are present here.

Important symbols and groups:

- Subgroup core builtins: `get_sub_group_id`, `get_sub_group_local_id`, `sub_group_barrier`, `sub_group_all/any`, `sub_group_broadcast`, `sub_group_reduce_*`, and inclusive/exclusive scans over scalar integer, `float`, and conditionally `half`/`double`.
- Extension-gated subgroup APIs:
  - `cl_khr_subgroup_extended_types`: vector broadcasts plus smaller integer reductions/scans.
  - `cl_khr_subgroup_non_uniform_vote`: `sub_group_elect`, non-uniform vote/all-equal.
  - `cl_khr_subgroup_ballot`: non-uniform broadcast, ballot masks, bit extraction/count/scans, `get_sub_group_*_mask`.
  - `cl_khr_subgroup_non_uniform_arithmetic`: non-uniform arithmetic, bitwise, and logical reductions/scans.
  - `cl_khr_subgroup_shuffle`, `_relative`, `_clustered_reduce`, `_rotate`: lane movement and clustered subgroup operations.
- Bit and dot-product extensions:
  - `cl_khr_extended_bit_ops`: `bitfield_insert`, signed/unsigned extract, `bit_reverse` across scalar/vector integer types.
  - `__opencl_c_integer_dot_product_input_4x8bit` and packed variant: `dot`, `dot_acc_sat`, and packed 4x8 operations.
  - ARM integer dot-product extension entry points: `arm_dot`, `arm_dot_acc`, `arm_dot_acc_sat`.
- Kernel clock extension: `clock_read_device`, `clock_read_work_group`, `clock_read_sub_group` and `*_hilo_*` variants gated by scope feature macros.
- Intel extensions:
  - `cl_intel_subgroups`: Intel subgroup shuffles, block reads/writes, image/global memory variants, and optional prefetch.
  - `cl_intel_subgroups_short/char/long`: typed subgroup broadcast/shuffle/reduce/scan and block IO for `short`, `char`, `long` families.
  - `cl_intel_subgroup_local_block_io`: local-memory block IO overloads.
  - `cl_intel_split_work_group_barrier`: split arrive/wait work-group barriers, with `memory_scope` overloads for OpenCL C 2.0+.
  - `cl_intel_device_side_avc_motion_estimation`: large AVC motion estimation API surface, wrapped in `#pragma OPENCL EXTENSION ... : begin/end`; includes MCE, IME, REF, SIC payload/result manipulation, image evaluation calls, wrappers, and type conversions.
  - `cl_intel_bfloat16_conversions`: bfloat16 packed-as-`ushort` conversion functions.
- AMD extensions:
  - `cl_amd_media_ops`: bitalign/bytealign/lerp/pack/SAD/unpack media ops.
  - `cl_amd_media_ops2`: bitfield, min/max/median3, and SAD-family operations.
- Cleanup at the end disables extensions with `#pragma OPENCL EXTENSION all : disable` and undefines internal helper macros `__opencl_c_named_address_space_builtins`, `__cnfn`, and `__ovld`.

Dependencies and configuration are almost entirely preprocessor-driven. Availability depends on OpenCL version macros such as `__OPENCL_C_VERSION__`, `CL_VERSION_2_0`, C++ OpenCL macro `__OPENCL_CPP_VERSION__`, feature macros like `__opencl_c_images`, `__opencl_c_read_write_images`, `__opencl_c_kernel_clock_scope_*`, and extension macros such as `cl_khr_fp16`, `cl_khr_fp64`, `cl_intel_subgroups`, and AMD/ARM extension flags. The declarations also depend on OpenCL scalar/vector types, image types, `sampler_t`, `memory_scope`, and Intel AVC opaque payload/result types defined earlier in the header.

Integration role: this file is a compiler-facing ABI/API surface for OpenCL source parsing and overload resolution. The repeated `__ovld` overload marker and `__conv`/`__cnfn` attributes communicate builtin behavior to Clang while preserving OpenCL’s overloaded builtin model across scalar and vector types. Backend lowering is not visible in this chunk, but these declarations define what user kernels may legally call under each extension configuration.

Risks and study notes:

- The overload matrix is large and manually repetitive; missing one type/width under an extension can create user-visible compile failures.
- Macro gating is the central correctness concern. A declaration exposed under the wrong feature macro could make Clang accept source that a target/device extension set does not support.
- Image overloads are carefully separated between `read_only`, `write_only`, and `read_write` image capabilities; changing guards could affect OpenCL version/profile compatibility.
- Some Intel AVC functions require image support; their non-image payload/result helpers remain visible inside the AVC extension block.
- The final `#pragma OPENCL EXTENSION all : disable` and macro undefines matter because this header enables extension-specific regions and uses internal helper attributes; leaking those states would affect subsequent user code.
