# Research: sources/llvm-project/clang/lib/Headers/hexagon_protos.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/clang/lib/Headers/hexagon_protos.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/clang/lib/Headers/hexagon_protos.h/chunk-5f8e64e581ea-00001-of-00002_research.md` |
| 2 | 262144-383410 | `Docs/researches/chunks/sources/llvm-project/clang/lib/Headers/hexagon_protos.h/chunk-5f8e64e581ea-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-5f8e64e581ea-00001-of-00002`

## `sources/llvm-project/clang/lib/Headers/hexagon_protos.h`

This is an automatically generated Clang header exposing Qualcomm Hexagon C intrinsics as `Q6_*` macro names mapped directly to Clang builtins such as `__builtin_HEXAGON_A2_add`, `__builtin_HEXAGON_M2_mpyi`, and `__builtin_HEXAGON_F2_sfadd`. The visible chunk starts at the file header and include guard `__HEXAGON_PROTOS_H_`, then defines a large catalog of instruction-level aliases.

Important visible symbol families:

- `A2`, `A4`, `A5`: scalar/vector ALU operations, bit operations, compares, saturating arithmetic, averaging, min/max, combine/split, rounding, and vector byte/halfword/word ops.
- `C2`, `C4`: predicate/control-register operations, predicate logic, compares, mux/vmux, mask generation, and compound predicate boolean expressions.
- `F2`: Hexagon floating-point conversion, classification, comparison, single-precision arithmetic, fixup, multiply-add/subtract, and immediate float construction.
- `L2`: circular-buffer load intrinsics using pointer update forms, e.g. `Q6_R_memb_IM_circ`, `Q6_P_memd_M_circ`.
- `M2`, `M4`, `M5`: multiply, multiply-accumulate, complex multiply, vector multiply, polynomial multiply, and saturating/rounding DSP-style operations.

Each intrinsic block documents assembly syntax, C prototype, instruction type, and execution slots before defining the public macro. These comments are important ABI/tooling metadata for users studying lowering behavior or mapping source intrinsics to Hexagon instructions. The macros themselves do not implement logic; they are compatibility names for Clang frontend builtins, so correctness depends on builtin definitions elsewhere in Clang/LLVM and Hexagon backend lowering.

Dependencies are implicit: the prototypes use typedef-like names such as `Word32`, `Word64`, `UWord32`, `UWord64`, `Byte`, `Float32`, and `Float64`, but those types are not defined in this visible chunk. Consumers must include this header in the intended Hexagon intrinsic environment where those names and `__builtin_HEXAGON_*` builtins are available.

Integration role: this header is a public compiler-provided interface layer for Hexagon code. It lets C/C++ source use stable `Q6_*` intrinsic names while Clang recognizes the target-specific builtins and lowers them to Hexagon instructions. It is especially relevant for DSP kernels, vectorized media code, and ABI/binary-tooling studies because the comments expose instruction names, operand forms, saturation/rounding modifiers, and execution-slot constraints.

Risks and caveats:

- The file is generated; manual edits would likely be overwritten and may desynchronize from builtin/backend definitions.
- Macro aliases provide no type checking beyond the underlying builtin call once expanded.
- Immediate operands such as `#s8`, `#u5`, `#u10`, `#m9`, or scaled forms like `#s4:3` are documented in comments but not enforced by the macro layer itself.
- Some operations have similar names but different signedness, saturation, rounding, lane selection, or accumulator behavior; confusion can silently produce different machine instructions.
- This is a partial chunk ending mid-entry at `Q6_P_vmpybu_RR`; later definitions and the closing include guard are not visible here.

Study notes: read the macro names structurally. `Q6_R_*` returns a 32-bit register value, `Q6_P_*` often returns a 64-bit register pair, and lowercase `p` names return predicate-like `Byte` values. Suffixes such as `_sat`, `_rnd`, `_s1`, `_conj`, `_acc`, `_nac`, `_RhRl`, and `_PP` encode saturation, rounding, shift amount, conjugation, accumulation/subtraction, lane selection, and operand widths. The block comments are the best local guide for mapping each C intrinsic to assembly syntax and execution resources.

### Chunk 2: `chunk-5f8e64e581ea-00002-of-00002`

## `sources/llvm-project/clang/lib/Headers/hexagon_protos.h`

Partial view of Clang’s Hexagon intrinsic compatibility header. This chunk is almost entirely macro aliases from public `Q6_*` intrinsic names to Clang builtin names such as `__builtin_HEXAGON_S2_asl_i_r`, `__builtin_HEXAGON_M7_vdmpy`, and `__builtin_HEXAGON_Y6_dmstart`. The comments document assembly syntax, C prototype, instruction type, and execution slots for each mapping.

Important symbol families include:

- Shift/rotate/vector shift aliases: `Q6_R_asl_*`, `Q6_P_asr_*`, `Q6_R_lsr_*`, `Q6_P_vasrh_*`, `Q6_P_vlsrw_*`, and arch-gated `Q6_*_rol_*`.
- Bit manipulation and extraction/insertion: `Q6_R_brev_R`, `Q6_R_cl0_R`, `Q6_R_ct1_P`, `Q6_R_extractu_RII`, `Q6_P_insert_PP`, `Q6_R_setbit_RI`, `Q6_p_tstbit_RR`.
- Packing, shuffling, saturation, splat/truncate/extend operations: `Q6_P_packhl_RR`, `Q6_P_shuffeb_PP`, `Q6_R_vsathb_*`, `Q6_P_vsatwh_P`, `Q6_P_vsxtbh_R`, `Q6_P_vzxtbh_R`.
- Memory/cache/data-movement builtins: circular stores like `Q6_memw_IMR_circ`, cache operations like `Q6_dccleana_A`, `Q6_l2fetch_AR`, and arch-68 data-mover controls like `Q6_dmstart_A`, `Q6_R_dmwait`.
- Floating point and audio/DSP-gated operations: `Q6_P_dfadd_PP`, `Q6_P_dfmpyll_PP`, `Q6_P_cmpyiw_PP`, `Q6_P_vdmpywacc_PP`.

Dependencies are compiler-provided Hexagon builtins and target feature macros. Availability is gated by `__HEXAGON_ARCH__` thresholds, `__HEXAGON_AUDIO__`, and `__HVX__`. At the end, this chunk includes `<hexagon_circ_brev_intrinsics.h>` unconditionally and `<hvx_hexagon_protos.h>` only when `__HVX__` is defined.

Integration role: this header is a source-level ABI/API bridge for Hexagon programmers, exposing stable Qualcomm-style `Q6_*` names while lowering directly to Clang target builtins. It is relevant to frontend builtin recognition, target-specific code generation, scheduling expectations, and compatibility with existing Hexagon DSP code.

Risks: macro aliases provide no type checking beyond the builtin call they expand to, so wrong argument widths or immediate ranges surface as compiler builtin diagnostics. Feature guards are critical: using arch- or audio-specific names without matching target flags will leave macros undefined. The repeated comments’ `__HEXAGON_ARCH___` spelling in `#endif` comments is cosmetic, but could confuse readers. Circular-memory intrinsics take pointer-like operands plus `BaseAddress`; misuse may affect generated addressing semantics.

Study notes: read the public macro name suffixes as a compact type/signature code: `R` for 32-bit register, `P` for 64-bit pair, `I` for immediate, lowercase `p` for predicate/byte-like predicate operands, and suffixes like `_sat`, `_rnd`, `_acc`, `_nac`, `_conj` for instruction modifiers. The comments are the primary map from C spelling to assembly spelling and execution slot constraints.
