# Research: sources/llvm-project/llvm/include/llvm/IR/IntrinsicsWebAssembly.td

Source group: `group-006214-5bacaac1ac22`
Grouped report: `Docs/researches/groups/group-006214-5bacaac1ac22_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/IntrinsicsWebAssembly.td`

Defines the WebAssembly target’s LLVM intrinsics in TableGen form under `TargetPrefix = "wasm"`, so generated intrinsic IDs/names become `llvm.wasm.*`. The file is declarative ABI/compiler-contract surface: it specifies operand/result types, memory and control-flow attributes, immediate-argument requirements, and some SelectionDAG metadata (`SDNPMemOperand`) that downstream LLVM IR, optimizers, and WebAssembly lowering rely on.

Important symbols and configuration:
- `llvm_table_ty` is a qualified pointer type used to model wasm tables in intrinsic signatures.
- Most entries use `DefaultAttrsIntrinsic`, but some intentionally use raw `Intrinsic` when default attributes would be wrong, notably trapping conversions (`not willreturn`) and atomic wait/notify (`not nosync`).
- Memory intrinsics: `int_wasm_memory_size` is marked `IntrReadMem` instead of `IntrNoMem` so it stays ordered relative to `memory.grow`; `int_wasm_memory_grow` returns the prior size and takes a type-matched delta.
- Reference/table intrinsics encode wasm GC/reference features: `ref.null`, `ref.is_null`, `ref.test`, `table.get/set/size/copy/grow/fill` across `externref`, `funcref`, and `exnref`.
- EH intrinsics model wasm-specific exception flow: `int_wasm_throw`, `int_wasm_rethrow`, `int_wasm_catch`, `int_wasm_get_exception`, `int_wasm_get_ehselector`, `int_wasm_landingpad_index`, `int_wasm_lsda`. Immediate tag indices are enforced with `ImmArg`.
- Atomic intrinsics (`memory_atomic_wait32/64`, `memory_atomic_notify`) precisely constrain pointer capture/read behavior and carry `SDNPMemOperand`, signaling real memory operands to codegen.
- SIMD coverage is broad: core SIMD (`swizzle`, `shuffle`, `bitselect`, `dot`, `pmin/pmax`, narrowing/extadd`), relaxed SIMD experimental ops, and half-precision experimental ops (`loadf16_f32`, `storef16_f32`, `f16x8` lane ops).
- TLS intrinsics (`tls_size`, `tls_align`, `tls_base`) expose runtime layout hooks; `tls_base` reads memory, unlike the purely query-style size/align intrinsics.

Dependencies and integration role:
- Depends on LLVM TableGen intrinsic machinery and canonical LLVM type markers like `llvm_anyint_ty`, `LLVMMatchType`, `LLVMSubdivide2VectorType`, and attribute descriptors such as `IntrReadMem`, `Throws`, `NoCapture`, `ImmArg`.
- Feeds generated intrinsic enums/declarations used by IR builders, verifier logic, optimization legality, SelectionDAG/GlobalISel lowering, and wasm backend passes such as the explicitly referenced `WasmEHPrepare` and `EHStreamer`.
- Acts as the boundary where wasm proposal features become visible to the rest of LLVM; comments mark some groups as experimental, which matters for backend feature-gating elsewhere.

Risks:
- Attribute mistakes here can cause illegal optimization, especially around sequencing (`memory.size`), trapping/non-returning behavior, atomics, and EH side effects.
- Experimental relaxed SIMD and half-precision intrinsics may lag instruction-set or proposal evolution; comments already note some are temporary until normal ISel patterns exist.
- Type specialization across ref kinds and vector forms creates a wide surface for mismatches between IR construction and backend lowering.
- `ImmArg` requirements are semantically important; violating them in callers or lowering would break encoding assumptions.

Study notes:
- Read this as a semantic contract, not implementation: real behavior lives in intrinsic generation, IR construction sites, and wasm lowering/codegen passes.
- The comments identify non-obvious optimizer constraints; those are likely the highest-value lines to correlate with backend bugs.
- Useful follow-up files, if available later, would be generated intrinsic headers plus wasm lowering/EH prepare code to see how these declarations are consumed.
