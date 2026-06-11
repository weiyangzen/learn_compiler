# Research: sources/llvm-project/llvm/include/llvm/IR/IntrinsicsX86.td

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/include/llvm/IR/IntrinsicsX86.td`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/include/llvm/IR/IntrinsicsX86.td/chunk-190497870169-00001-of-00002_research.md` |
| 2 | 262144-391429 | `Docs/researches/chunks/sources/llvm-project/llvm/include/llvm/IR/IntrinsicsX86.td/chunk-190497870169-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-190497870169-00001-of-00002`

## `sources/llvm-project/llvm/include/llvm/IR/IntrinsicsX86.td`

**Purpose:** TableGen source defining LLVM IR intrinsics with the `llvm.x86.*` namespace. This chunk maps many x86 architectural instructions and Clang builtins to LLVM intrinsic declarations, including scalar system instructions, SSE/MMX, AVX/AVX2, AVX-512, AVX10.2, crypto, atomics, gather/scatter, mask operations, conversions, and memory/state-management instructions.

**Important symbols/configuration:** The dominant pattern is `let TargetPrefix = "x86" in { ... }`, which prefixes intrinsic names. Definitions use `Intrinsic` and `DefaultAttrsIntrinsic` with LLVM TableGen type tokens such as `llvm_i32_ty`, `llvm_v4f32_ty`, `llvm_v16i1_ty`, `llvm_ptr_ty`, `llvm_x86mmx_ty`, `llvm_anyvector_ty`, and `LLVMMatchType`. Many definitions attach `ClangBuiltin<"...">`, binding frontend builtins like `__builtin_ia32_rdtsc`, `__builtin_ia32_pclmulqdq128`, and AVX-512 mask builtins to LLVM intrinsic IDs.

**Dependency model:** This file depends on LLVM TableGen intrinsic classes, type aliases, and intrinsic property markers defined elsewhere in LLVM’s TableGen infrastructure. Key attributes include `IntrNoMem`, `IntrReadMem`, `IntrWriteMem`, `IntrArgMemOnly`, `IntrHasSideEffects`, `Commutative`, and `ImmArg<ArgIndex<N>>`. These properties are ABI/codegen-relevant because they affect optimization legality, immediate operand checking, memory dependency modeling, and instruction selection.

**Integration role:** These definitions are consumed by LLVM’s TableGen pipeline to generate intrinsic enums, declarations, verifier metadata, Clang builtin lowering hooks, and backend selection interfaces. The file acts as a contract between Clang x86 builtin APIs, LLVM IR intrinsic names, and X86 backend lowering patterns. Intrinsic signatures encode exact lane widths, mask types, pointer operands, immediate positions, and result tuples.

**Notable groups visible:** Early sections define traps, Windows SEH markers, FLAGS read/write, `rdtsc`/`rdtscp`, `rdpmc`, `rdpid`, lock bit-test/arithmetic intrinsics, CET shadow-stack operations, processor-register access, FS/GS base access, FXSR/XSAVE state operations, protection-key instructions, `rdrand`/`rdseed`, ADX carry/borrow, RTM, and cache flush/writeback instructions. Vector-heavy sections define SSE through AVX10.2 families, including arithmetic, comparisons, conversions, shifts, blends, permutations, gathers/scatters, VNNI, GFNI, AES/PCLMUL, BITALG, mask operations, compression/expansion, and AVX-512 truncation/saturation conversion families.

**Risks and sharp edges:** Attribute accuracy is critical. Mislabeling memory behavior as `IntrNoMem` or `IntrArgMemOnly` can allow invalid reordering or elimination; the file explicitly notes exceptions for gather/scatter addressability and an `ldmxcsr` FIXME. `ImmArg` indices must match signatures exactly or frontend verification/lowering can break. Several intrinsics are marked deprecated or not used by Clang pending signaling-comparison behavior, so readers should not assume every definition is an active frontend path. Some side-effecting instructions intentionally omit pure attributes, such as randomness, fences, transactional memory, state save/restore, and `vzero*`.

**Study notes:** Read this as declarative ABI between frontend builtins and backend instruction semantics. For each intrinsic, track four things: result type, operand list, immediate constraints, and memory/side-effect attributes. Width suffixes (`_128`, `_256`, `_512`) generally mirror vector register width, while mask operands vary between integer masks like `llvm_i8_ty`/`llvm_i16_ty` and vector predicate masks like `llvm_v8i1_ty`. This chunk is partial and ends mid AVX10 saturated conversion definition, so later definitions and closing structure are not visible here.

### Chunk 2: `chunk-190497870169-00002-of-00002`

## `sources/llvm-project/llvm/include/llvm/IR/IntrinsicsX86.td`

Partial TableGen source defining LLVM IR intrinsics for x86 target features. This chunk is mostly declarative: each `def int_x86_*` maps an LLVM intrinsic name to optional Clang builtin spelling, return/input LLVM IR types, and intrinsic attributes.

Purpose:
- Extends the x86 intrinsic registry for SHA/SHA512, cache/control instructions, AMX, AVX512-BF16, AVX512-FP16, AVX10, SM3/SM4, RAO-INT, UINTR, MSR access, and MOVRS/prefetch-style instructions.
- Uses `let TargetPrefix = "x86"` blocks so generated intrinsic names are under the x86 intrinsic namespace.
- Bridges frontend builtins such as `__builtin_ia32_sha1rnds4`, `__builtin_ia32_tileloadd64`, and many AVX10/AVX512 builtins to LLVM intrinsic IDs.

Important symbols/configuration:
- `DefaultAttrsIntrinsic` is used for pure/vector operations with default intrinsic attributes, commonly paired with `IntrNoMem`.
- Plain `Intrinsic` is used for operations with side effects, memory behavior, or target state effects.
- `ClangBuiltin<"...">` exposes the intrinsic to Clang builtin lowering.
- `ImmArg<ArgIndex<N>>` marks operands that must be compile-time immediates, notably rounding controls, predicates, tile register indexes, comparison controls, and AMX tile operands.
- Memory attributes vary by operation:
  - `IntrNoMem` for pure vector/math/hash transformations.
  - `IntrReadMem` and sometimes `IntrArgMemOnly` for load-like operations.
  - `IntrArgMemOnly` for atomic/memory-argument intrinsics such as `cmpccxadd` and RAO-INT operations.
  - `IntrInaccessibleMemOnly` for `urdmsr`/`uwrmsr`.
- AMX internal intrinsics introduce and consume `llvm_x86amx_ty`, alongside public tile-register builtins using immediate `i8` tile IDs.

Dependencies:
- Depends on LLVM TableGen intrinsic classes and type aliases such as `llvm_v4i32_ty`, `llvm_v32f16_ty`, `llvm_v32bf16_ty`, `llvm_ptr_ty`, `llvm_x86amx_ty`, `llvm_anyvector_ty`.
- Depends on generated intrinsic/builtin infrastructure consuming `.td` definitions.
- The declarations must align with target instruction selection patterns and Clang builtin declarations elsewhere, though those files are not visible in this chunk.

Integration role:
- This file is an ABI/codegen contract between Clang builtins, LLVM IR intrinsic IDs, and x86 backend lowering.
- Vector width suffixes encode 128/256/512-bit forms through explicit LLVM vector types.
- Masked forms include passthrough operands plus mask operands such as `i8`, `i16`, `i32`, or vector predicate types.
- Internal AMX forms appear designed for lowering tile operations into typed `llvm_x86amx_ty` values, while public forms model architectural tile side effects.

Risks:
- Type or mask-width mismatches are high-risk because generated intrinsic signatures become compiler-facing APIs.
- Missing `ImmArg` on control operands could allow invalid non-constant IR and break instruction selection.
- Incorrect memory attributes could permit invalid optimization around side-effecting instructions, especially cache, monitor/wait, MSR, enqueue, AMX, and atomic-style operations.
- Builtin spelling inconsistencies can break Clang lowering even if the intrinsic declaration itself is valid.
- This chunk starts mid-definition, so nearby surrounding context may contain related grouped declarations not visible here.

Study notes:
- Read this as a signature catalog: intrinsic name, builtin name, return type, parameter types, then optimizer constraints.
- AVX512-FP16 and AVX10 sections are mostly systematic families; compare suffixes, vector widths, masks, and immediate positions.
- AMX is the most structurally distinct area because it has both public tile ID intrinsics and internal `llvm_x86amx_ty` value intrinsics.
- Memory-sensitive intrinsics deserve extra attention when studying optimizer behavior; pure vector intrinsics mostly affect type/legalization and instruction selection.
