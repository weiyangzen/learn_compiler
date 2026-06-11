# Research: sources/llvm-project/clang/lib/Headers/hvx_hexagon_protos.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/clang/lib/Headers/hvx_hexagon_protos.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/clang/lib/Headers/hvx_hexagon_protos.h/chunk-526a0682ee26-00001-of-00002_research.md` |
| 2 | 262144-277560 | `Docs/researches/chunks/sources/llvm-project/clang/lib/Headers/hvx_hexagon_protos.h/chunk-526a0682ee26-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-526a0682ee26-00001-of-00002`

## `sources/llvm-project/clang/lib/Headers/hvx_hexagon_protos.h`

This chunk is the beginning and most of an automatically generated Clang header exposing Qualcomm Hexagon HVX C intrinsics as `Q6_*` preprocessor macros. It is gated by `#ifdef __HVX__`, so the declarations only exist for HVX-enabled compilation. The file maps documented assembly forms and C intrinsic prototypes onto Clang Hexagon builtins such as `__builtin_HEXAGON_V6_vaddw`, `__builtin_HEXAGON_V6_vmpyhv`, and many architecture-specific variants.

Important configuration symbols are `__HVX__`, `__HVX_LENGTH__`, `__HVX_ARCH__`, and `__HVX_IEEE_FP__`. `__BUILTIN_VECTOR_WRAP(a)` appends `_128B` to builtin names when `__HVX_LENGTH__ == 128`, otherwise leaving names unchanged. This is central ABI/codegen plumbing: the same `Q6_*` macro names resolve to 64-byte or 128-byte HVX builtin variants depending on target configuration.

The visible macros cover broad HVX operation families: vector extraction/combine/splat/zero, predicate boolean ops, predicated vector stores, arithmetic add/sub/abs/avg/min/max, shifts and alignment, comparisons, multiply/accumulate forms, pack/unpack/shuffle/deal/delta, gather/scatter, and newer floating/quantized formats. Predicate-returning macros frequently convert through `__builtin_HEXAGON_V6_vandvrt(..., -1)` and `__builtin_HEXAGON_V6_vandqrt(..., -1)`, indicating an internal representation bridge between vector and predicate forms.

Architecture feature gates add newer intrinsic families progressively: `__HVX_ARCH__ >= 62` adds byte splats, carry ops, extra saturating arithmetic, LUT immediate forms, and more; `>= 65` adds byte abs, gather/scatter, prefix sums, more conversions and multiply-accumulate forms; `>= 66`, `>= 68`, `>= 69`, `>= 73`, `>= 79`, and `>= 81` expose later ISA features including qf/hf/sf/bf/f8 floating or quantized operations. Some floating-point macros additionally require `defined __HVX_IEEE_FP__`.

Dependencies are entirely compiler-provided: this header assumes Clang recognizes HVX vector types like `HVX_Vector`, `HVX_VectorPair`, `HVX_VectorPred`, and scalar aliases like `Word32`/`Word64`, plus the many `__builtin_HEXAGON_V6_*` functions. Those types are not defined in this chunk, so callers must include the surrounding Hexagon header stack that defines them.

Integration role: this is a user-facing intrinsic compatibility layer. Source code written against Qualcomm-style `Q6_*` intrinsics can compile through Clang while preserving instruction selection detail, including assembly syntax, operand widths, predicate polarity, saturation, rounding, accumulator behavior, memory access kind, and slot metadata in comments.

Risks and study notes: because this is macro-based, arguments may be evaluated inside builtin calls without type abstraction or side-effect protection. Immediate operands such as `#u3`, `#u1`, and `Rt8` are represented as `Word32` parameters in macro names, but correctness likely depends on compiler builtin constraints. The file is generated and should not be edited manually. This chunk ends mid-definition at `Q6_Vbf_equals_Wqf32`, so the full macro body and trailing include guards are not visible here.

### Chunk 2: `chunk-526a0682ee26-00002-of-00002`

## `sources/llvm-project/clang/lib/Headers/hvx_hexagon_protos.h`

Partial view of Clang’s Hexagon HVX intrinsic prototype header. This chunk defines macro wrappers for HVX vector instructions, almost entirely gated by `#if __HVX_ARCH__ >= 81`, with final closure of `#if __HVX__` and the header guard.

Purpose: expose C intrinsic-style names such as `Q6_Vqf16_equals_Vhf` and `Q6_Q_vcmp_eq_VsfVsf` that lower to Clang Hexagon builtins via `__BUILTIN_VECTOR_WRAP(...)`. The comments document the intended assembly syntax, C prototype, instruction type, and execution slots.

Important symbols/configuration:
- `__HVX_ARCH__ >= 81`: enables these newer HVX conversion, comparison, log2, negation, and subtraction intrinsics.
- `__HVX__`: outer feature guard closed at the end of the chunk.
- Types referenced in prototypes: `HVX_Vector`, `HVX_VectorPair`, `HVX_VectorPred`.
- Conversion macros include `Q6_V_equals_Vqf16`, `Q6_Vh_equals_Vhf_rnd`, `Q6_Wqf16_equals_V`, `Q6_Vqf16_equals_Vhf`, `Q6_Vqf32_equals_Vsf`.
- Predicate comparison macros cover half-float and single-float equality: `Q6_Q_vcmp_eq_*`, plus accumulating variants using `and`, `or`, and `xor`.
- Math-like vector macros include `Q6_Vw_vilog2_*`, `Q6_Vqf16_vneg_*`, `Q6_Vqf32_vneg_*`, and mixed subtract forms.

Dependencies:
- Relies on Clang-provided Hexagon builtins such as `__builtin_HEXAGON_V6_vconv_qf16_hf`, `__builtin_HEXAGON_V6_veqsf`, `__builtin_HEXAGON_V6_vilog2_sf`, and related names.
- Predicate wrappers compose multiple builtins: comparison builtins feed into `__builtin_HEXAGON_V6_vandqrt`; accumulated predicate inputs are normalized through `__builtin_HEXAGON_V6_vandvrt((Qx), -1)`.

Integration role: this header is a public-ish compiler intrinsic layer mapping Qualcomm Hexagon HVX assembly operations to C macros. User code including the header can write stable `Q6_*` intrinsic names while Clang lowers them to target-specific builtins and ultimately HVX instructions.

Risks:
- These are macros, so arguments may be evaluated inside builtin wrapper expressions and receive limited type checking compared with real functions.
- Availability is architecture-gated; using these names below HVX arch 81 will leave them undefined.
- Predicate macros are not simple one-to-one builtin aliases; they perform mask normalization/wrapping, so changing helper builtins like `vandqrt`/`vandvrt` semantics would affect observable behavior.
- The visible chunk ends nested preprocessor conditionals; mismatched guards elsewhere would break all downstream inclusion.

Study notes:
- The naming scheme encodes result type, operation, and operand types: for example `Q6_Vqf32_vsub_VsfVqf32` returns qf32 vector data from sf and qf32 operands.
- Comments are valuable ABI/tooling metadata: assembly syntax and execution slots can be used to verify builtin lowering or instruction selection tests.
- Most definitions are thin aliases; the equality predicate variants are the main compositional pattern worth studying in this chunk.
