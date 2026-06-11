# Research: sources/llvm-project/clang/include/clang/CIR/Dialect/IR/CIROps.td

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/clang/include/clang/CIR/Dialect/IR/CIROps.td`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/clang/include/clang/CIR/Dialect/IR/CIROps.td/chunk-a58700c425d3-00001-of-00002_research.md` |
| 2 | 262144-278809 | `Docs/researches/chunks/sources/llvm-project/clang/include/clang/CIR/Dialect/IR/CIROps.td/chunk-a58700c425d3-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-a58700c425d3-00001-of-00002`

## `sources/llvm-project/clang/include/clang/CIR/Dialect/IR/CIROps.td`

This TableGen file defines a large portion of Clang CIR’s MLIR dialect operations. The visible chunk covers operation declarations, enum attributes, traits, assembly formats, builders, verifiers/folders flags, interfaces, and lowering metadata for core CIR IR constructs. It is source-generative infrastructure: MLIR TableGen consumes these definitions to generate C++ op classes, parsers/printers, verifiers, builders, and selected LLVM/C++ ABI lowering scaffolding.

Important foundational symbols include `LLVMLoweringInfo`, `LoweringBuilders`, and `CIR_Op`. `CIR_Op` extends MLIR `Op<CIR_Dialect,...>` and adds CIR-specific lowering controls: `hasCXXABILowering`, `hasLLVMLowering`, `isLLVMLoweringRecursive`, `extraLLVMLoweringPatternDecl`, and `customLLVMLoweringConstructorDecl`. These fields are ABI/binary-tooling relevant because they control whether CIR ops participate in automatic lowering to LLVM dialect or require custom lowering. The file depends heavily on CIR dialect/type/attribute definitions and interfaces from `CIRDialect.td`, `CIRTypes.td`, `CIRAttrs.td`, `CIRAttrConstraints.td`, `CIROpInterfaces.td`, and `CIRLoopOpInterface.td`, plus MLIR symbol, function, control-flow, memory-slot, side-effect, and loop interfaces.

The chunk defines value and memory primitives such as `cir.const`, `cir.cast`, `cir.alloca`, `cir.load`, `cir.store`, `cir.copy`, `cir.libc.memcpy`, `cir.libc.memmove`, and `cir.libc.memset`. These encode typed CIR memory semantics, including volatile/atomic load-store attributes, alignment, memory order/sync scope enums, dynamic stack allocation, promotion interfaces, and explicit memory effects. Several operations expose helpers such as `ConstantOp::isNullPtr`, `AllocaOp::isDynamic`, `CastOp::isAllocaPreservingCast`, and `CopyOp::getCopySizeInBytes`.

Control-flow coverage is broad: structured ops include `cir.if`, `cir.scope`, `cir.cleanup.scope`, `cir.switch`, `cir.case`, `cir.while`, `cir.do`, `cir.for`, `cir.ternary`, `cir.await`, and coroutine body/return ops. Flattened CFG-oriented ops include `cir.br`, `cir.brcond`, `cir.switch.flat`, `cir.try_call`, `cir.resume.flat`, and exception-dispatch operations. Many structured operations explicitly set `hasLLVMLowering = false`, indicating they must be lowered or flattened before direct LLVM lowering.

C++ ABI and object-model support is central. Visible definitions include `cir.dyn_cast`, vtable/VTT address operations, base/derived class pointer adjustments, pointer-to-data-member and pointer-to-member-function casts, `cir.get_runtime_member`, `cir.get_method`, array constructor/destructor ops, `cir.delete_array`, static local initialization, and exception operations. Many of these set `hasCXXABILowering = true` and disable direct LLVM lowering, reflecting a staged lowering model where high-level C++ semantics are converted through ABI-aware passes.

Arithmetic, vector, complex, and builtin support is extensive. The chunk defines unary/binary arithmetic with overflow flags, checked overflow ops, comparisons including C++20 three-way comparison, shifts, selects, bit operations, rotates, floating-point classification, math builtins with automatic LLVM op names, vector create/insert/extract/compare/shuffle/splat/ternary ops, and complex create/part/arithmetic ops. Some ops use automatic lowering through `llvmOp`, while others clear it for custom lowering, e.g. `fmaxnum`/`fminnum` needing special fast-math handling.

Exception handling is represented both structurally and in flattened form. `cir.try`, `cir.throw`, `cir.alloc.exception`, `cir.catch_param`, `cir.eh.inflight_exception`, `cir.eh.typeid`, `cir.eh.setjmp`, `cir.eh.longjmp`, `cir.eh.initiate`, `cir.eh.terminate`, `cir.eh.dispatch`, `cir.begin_cleanup`, `cir.end_cleanup`, `cir.begin_catch`, `cir.end_catch`, and `cir.init_catch_param` appear in the visible chunk. The file ends mid-definition at `CIR_ConstructCatchParamOp`, so subsequent EH parameter construction details are unavailable.

Risks and study notes: several comments mark missing or future verification, especially around load/store atomics and evolving function/global properties. Many ops rely on custom assembly formats and external C++ definitions for verification, folding, canonicalization, and lowering; this file alone defines the surface contract but not behavior. ABI-sensitive operations encode assumptions such as Itanium dynamic-cast/vtable/VTT behavior, C++ cleanup rules, exception token flow, pointer-to-member representation, and array construction/destruction semantics. When studying this file, track each op’s traits, memory effects, lowering flags, and verifier/folder declarations together, because those determine whether an operation is high-level CIR, flattening-only CIR, ABI-lowered CIR, or directly lowerable LLVM-facing CIR.

### Chunk 2: `chunk-a58700c425d3-00002-of-00002`

## `sources/llvm-project/clang/include/clang/CIR/Dialect/IR/CIROps.td`

This chunk defines a tail portion of Clang CIR dialect operations in MLIR TableGen, mostly exception-handling support, atomic operations, and a few target/libc/compiler-intrinsic-style operations. It ends the `CIROps.td` include guard.

Important symbols and operations:

- `cir.construct_catch_param`: models target-specific setup for binding an in-flight exception to a catch parameter before `cir.begin_catch`.
  - Inputs: `!cir.eh_token`, catch parameter address, `CIR_InitCatchKind`, optional `copy_fn`.
  - Uses `SymbolUserOpInterface`.
  - Explicitly has `hasLLVMLowering = false`; lowering is deferred to EH ABI lowering.
  - ABI relevance: description calls out Itanium behavior involving `__cxa_get_exception_ptr`, copy construction, and target-specific erasure for Microsoft ABI.

- `CIR_AtomicFetchKind`: enum attribute for atomic fetch/update binary operations:
  - `add`, `sub`, `and`, `xor`, `or`, `nand`, `max`, `min`, `uinc_wrap`, `udec_wrap`.

- `cir.atomic.fetch`: C/C++ atomic fetch-and-update.
  - Enforces result/value type match and pointer pointee/value type match.
  - Operands include pointer, value, binop, memory order, sync scope, volatile flag, and `fetch_first`.
  - Has verifier and extra LLVM lowering pattern declarations for post-op and min/max post-op construction.
  - Important semantic split: result is either old loaded value or updated value depending on `fetch_first`.

- `cir.atomic.xchg`: atomic exchange.
  - Enforces result/value match and pointer pointee/value match.
  - Includes memory order, sync scope, volatile flag.
  - Represents `__atomic_exchange`, `__atomic_exchange_n`, and `__c11_atomic_exchange`.

- `cir.atomic.cmpxchg`: atomic compare-and-exchange.
  - Results: old value and success boolean.
  - Operands: pointer, expected, desired, success/failure memory orders, sync scope, optional alignment, `weak`, volatile.
  - Type constraints require expected/desired/old consistency and pointer pointee match.
  - Models weak compare-exchange spurious failure behavior.

- `cir.atomic.test_and_set` and `cir.atomic.clear`:
  - Operate on `!cir.ptr<!s8i>`.
  - Include memory order, optional alignment, volatile.
  - `test_and_set` returns `!cir.bool`; `clear` has no result.
  - Notably, their assembly formats do not print the optional `alignment` explicitly except through `attr-dict`.

- `cir.atomic.fence`:
  - Models thread/signal fence builtins.
  - Takes memory ordering and optional sync scope.
  - Assembly allows optional `syncscope(...)`.

- `cir.block_address`:
  - Pure op producing a `!cir.ptr<!cir.void>` address for a label inside a function.
  - Models GCC labels-as-values / computed goto.
  - Uses `CIR_BlockAddrInfoAttr`.
  - Has a custom LLVM lowering constructor with `LLVMBlockAddressInfo &`.

- `cir.cpuid`:
  - CPU information query operation.
  - Writes to a pointer to signed 32-bit integers and takes function/sub-function IDs.
  - Represents target-specific CPU feature/query behavior.

- `cir.libc.memchr`:
  - Libc `memchr` abstraction.
  - Reads from `void*`, takes signed 32-bit pattern and unsigned 64-bit length, returns `void*`.

- `cir.launder`:
  - Pointer-to-pointer same-type operation modeling C++ `std::launder`/launder semantics as an optimization boundary.
  - Uses `SameOperandsAndResultType`.

Dependencies visible in this chunk are MLIR/TableGen operation traits, constraints, and CIR-specific types/attributes such as `CIR_PointerType`, `CIR_MemOrder`, `CIR_SyncScopeKind`, `CIR_EhTokenType`, `FlatSymbolRefAttr`, `UnitAttr`, and memory-effect markers like `MemRead`/`MemWrite`.

Integration role: this file is declarative dialect source. It defines CIR operation syntax, operands/results, verification hooks, type constraints, lowering hooks, and assembly formats consumed by MLIR TableGen-generated C++ code. Several ops are explicitly tied to ABI lowering, LLVM lowering, C/C++ builtin lowering, or target-specific behavior.

Risks and study notes:

- Atomic ops carry subtle correctness requirements around memory ordering, sync scope, volatile, alignment, weak CAS, and return-value semantics.
- `cir.atomic.fetch` has verifier/lowering complexity because integer and floating-point operations differ, especially min/max and post-operation result construction.
- `construct_catch_param` is ABI-sensitive and intentionally not directly LLVM-lowered here; consumers must handle it before final lowering.
- Assembly-format choices matter for round-tripping IR. Optional attributes like alignment may only appear through `attr-dict` in some ops.
- `block_address`, `cpuid`, and EH operations are target/ABI-sensitive and likely require coordinated lowering support outside this TableGen chunk.
