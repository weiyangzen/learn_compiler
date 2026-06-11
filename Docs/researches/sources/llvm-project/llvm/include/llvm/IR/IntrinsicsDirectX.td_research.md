# Research: sources/llvm-project/llvm/include/llvm/IR/IntrinsicsDirectX.td

Source group: `group-006208-2d10a96a1458`
Grouped report: `Docs/researches/groups/group-006208-2d10a96a1458_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/IntrinsicsDirectX.td`
- Purpose: Defines `llvm.dx.*` intrinsics for DirectX/DXIL-style shader semantics: thread/group IDs, resource handle construction and access, texture sampling, wave operations, math helpers, barriers, and shader IO.
- Important structure:
  - `let TargetPrefix = "dx"` scopes names.
  - Resource subsystem dominates the file: handle creation (`...handlefrombinding`, `...handlefromimplicitbinding`), pointer extraction, typed/raw buffer loads/stores, cbuffer row loads, dimension queries, sampling/gather/load-level/LOD ops, and handle casts.
  - Math/shader ops include `dot*`, `fdot/sdot/udot`, clamp/saturate, lerp, normalize, rsqrt, derivatives, bit scans, conversions, and packed dot-add forms.
  - Wave/quad intrinsics are marked `IntrConvergent` where lane/wave semantics matter (`wave_*`, `quad_*`, barriers).
  - Many scalar/vector-friendly ops use `IntrTriviallyScalarizable`.
- Dependencies/configuration:
  - Heavy use of `llvm_any_ty`, `llvm_anyfloat_ty`, `llvm_anyint_ty`, `LLVMMatchType`, and scalar/vector-width helpers to represent DXIL’s overloaded resource and math model.
  - Comments explicitly document special ABI-like contracts, e.g. `dx.resource.load.cbufferrow_*` must total 128 bits in return size.
  - Opaque DirectX resource handles are represented via `llvm_any_ty`, with comments noting `target("dx.")` handle types and a cast intrinsic bridging handle representations.
- Integration role:
  - This file is the IR schema for DirectX-specific semantics that ordinary LLVM instructions cannot express, especially resource access and wave-synchronous behavior.
  - Attribute choices here are central to legal optimization: `IntrReadMem`/`IntrWriteMem` on resource ops, `IntrConvergent` on wave/barrier/input-output operations, and no-memory math intrinsics for HLSL-style builtins.
- Risks:
  - Overloaded `llvm_any_ty` resource signatures are powerful but weakly self-documenting; correctness depends on callers pairing the right handle kinds with the right intrinsic families.
  - Convergent ops must not be duplicated/reordered like pure math; missing or wrong `IntrConvergent` would be dangerous.
  - Some barrier and discard-style intrinsics have minimal attribute sets, so downstream passes must already understand their special control/memory implications.
  - Multi-result intrinsics (`load_typedbuffer`, `load_rawbuffer`, cbuffer row loads, `splitdouble`) require care when tracing generated IR.
- Study notes:
  - Best read in groups: resource handles/access, texture sampling, wave ops, scalar/vector math, barriers, shader IO.
  - The comments near handle creation and cbuffer loads are the clearest guides to intended ABI/lowering contracts.
