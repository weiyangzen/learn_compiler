# Research: sources/llvm-project/clang/include/clang/Basic/riscv_sifive_vector.td

Source group: `group-004797-944c3e2fd9f5`
Grouped report: `Docs/researches/groups/group-004797-944c3e2fd9f5_research.md`

## `sources/llvm-project/clang/include/clang/Basic/riscv_sifive_vector.td`
- Purpose: TableGen builtin inventory for SiFive VCIX and SiFive matrix/tile/vector extensions on RISC-V.
- Important symbols/configuration:
  - Includes `riscv_vector_common.td` and builds a large local helper layer:
    - `IsFloat`, `VCIXSuffix`, `VCIXBuiltinSet`, `RVVVCIXBuiltinSet`, `RVVSFTileLoadStoreBuiltinSet`, `RVVSFMatMulBuiltinSet`, `RVVSFMatMulFloatBuiltinSet`, and others.
  - Two major domains are visible:
    - VCIX/vector arithmetic builtins under feature flags like `xsfvcp`, `xsfvqmaccdod`, `xsfvqmaccqoq`, `xsfvfexp*`, `xsfvfwmaccqqq`, `xsfvfnrclipxfqf`.
    - SiFive matrix/tile builtins under `xsfmmbase` and related matrix-multiply feature flags (`xsfmm32a8i`, `xsfmm32a16f`, `xsfmm32a32f`, `xsfmm32a8f`, `xsfmm64a64f`).
  - Multiple helper multiclasses synthesize wide builtin families from compact prototype/range specs; many names are generated through `defm` rather than written explicitly.
  - Like the Andes file, some families use `ManualCodegen` for custom intrinsic type selection and operand assembly, especially policy/rounding-sensitive conversions and tile load/store setup.
  - Feature gating sometimes depends on both extension names and ABI width, e.g. `["xsfvcp", "64bit"]` when a GPR form requires 64-bit support.
- Dependencies:
  - Relies heavily on the generic RVV builtin framework from `riscv_vector_common.td`.
  - Manual codegen depends on LLVM IR builder APIs.
  - Internal helper classes here are layered enough that later definitions often depend on locally defined multiclasses rather than directly on RVV primitives.
- Integration role:
  - Acts as the frontend declaration layer for SiFive’s vendor vector/matrix ecosystem, covering ordinary vector ops, special narrowing/rounding ops, tile moves/load-store, and matrix multiply builtins.
  - Encodes extension-specific feature requirements, overloading policy, LMUL ranges, tile-specific VL behavior, and intrinsic type widening.
- Risks:
  - This file is meta-heavy: many builtin families are generated indirectly, so review requires tracing helper multiclasses before individual `defm` uses make sense.
  - Feature combinations are dense and vendor-specific; wrong `RequiredFeatures` or `UseGPR` conditions can expose illegal APIs.
  - Manual codegen has the same operand-order fragility seen in the Andes file.
  - Tile/matrix builtins disable normal VL/masking in many places, which makes them semantically distinct from standard RVV and easy to mis-handle.
- Study notes:
  - Read top-down: helper classes first, then feature blocks.
  - Separate “VCIX vector builtins” from “SiFive tile/matrix builtins”; they share infrastructure but model different hardware interfaces.
  - The `prototype` strings and `IntrinsicTypes` lists are especially important here because many operations use custom operand/result widening and nonstandard tile register types.
