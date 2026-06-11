# Research: sources/llvm-project/llvm/include/llvm/IR/IntrinsicsVE.td

Source group: `group-006213-240136ecd175`
Grouped report: `Docs/researches/groups/group-006213-240136ecd175_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/IntrinsicsVE.td`

Purpose: Defines LLVM intrinsics for the VE target, mixing a small hand-written set with a generated bulk include.

Important symbols/configuration:
- `let TargetPrefix = "ve"` places these intrinsics in the VE namespace.
- Hand-written builtins:
  - `int_ve_vl_pack_f32p`, `int_ve_vl_pack_f32a` map Clang VE builtins to `llvm_i64_ty` results with memory-read attributes.
  - `int_ve_vl_extract_vm512u/l` and `int_ve_vl_insert_vm512u/l` manipulate predicate/mask vector types `v512i1` and `v256i1`.
- `DefaultAttrsIntrinsic` is used for the packing operations, while mask extract/insert use plain `Intrinsic` with `IntrNoMem`.
- `include "llvm/IR/IntrinsicsVEVL.gen.td"` pulls in auto-generated VE vector-length intrinsic definitions.

Dependencies:
- Depends on the same LLVM TableGen intrinsic framework and custom LLVM vector mask types `LLVMType<v256i1>` / `LLVMType<v512i1>`.
- Also depends on the generated file `IntrinsicsVEVL.gen.td`, which likely contains the majority of VE intrinsics; its contents are not visible here.

Integration role:
- Provides the manually maintained portion of the VE intrinsic API, especially cases that either predate or sit outside the generator pipeline.
- Serves as the entry point tying Clang VE builtins to LLVM IR intrinsic forms before backend lowering.

Risks:
- Since most VE definitions are generated elsewhere, hand-written entries can diverge in naming, attributes, or type conventions from generated ones.
- Memory-effect modeling on the pack intrinsics is minimal (`IntrReadMem` only visible here); if aliasing or argument-memory-only behavior matters, it must be handled consistently elsewhere.
- The include-based split means understanding full target coverage requires the generated file; this file alone is incomplete by design.

Study notes:
- This file is intentionally thin: treat it as a patch panel for special-case VE intrinsics plus a hook into generated definitions.
- The `u`/`l` suffixes on mask extract/insert likely represent upper/lower halves of a 512-bit mask split into 256-bit masks; that interpretation is strongly suggested by the visible types.
- If researching VE intrinsic coverage, the generated include is the next required artifact, but no claims about it should be made from this prompt alone.
