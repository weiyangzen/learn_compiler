# Research: sources/llvm-project/llvm/lib/IR/AutoUpgrade.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/lib/IR/AutoUpgrade.cpp`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/IR/AutoUpgrade.cpp/chunk-50b968dfd8b2-00001-of-00002_research.md` |
| 2 | 262144-289611 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/IR/AutoUpgrade.cpp/chunk-50b968dfd8b2-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-50b968dfd8b2-00001-of-00002`

## `sources/llvm-project/llvm/lib/IR/AutoUpgrade.cpp`

**Purpose:** Implements LLVM IR auto-upgrade logic for deprecated intrinsics, metadata formats, global variables, debug info, NVVM annotations, ARC runtime markers, bitcast behavior, and target-specific ABI/signature changes. This chunk covers declaration detection/upgrading, call rewriting, global ctor/dtor upgrade, TBAA upgrade, debug-info stripping/record conversion, NVVM metadata migration, and part of ARC runtime upgrading.

**Important symbols/configuration:**
- `DisableAutoUpgradeDebugInfo`: command-line opt disabling debug-info auto-upgrade.
- `UpgradeIntrinsicFunction`, `UpgradeIntrinsicCall`, `UpgradeCallsToIntrinsic`: central intrinsic declaration/call upgrade pipeline.
- `upgradeIntrinsicFunction1`: dispatches by intrinsic name prefix after `llvm.` and decides whether an intrinsic needs remangling, replacement declaration, or call-level expansion.
- Target-specific declaration helpers:
  - X86: `shouldUpgradeX86Intrinsic`, `upgradeX86IntrinsicFunction`, BF16/mask/signature helpers.
  - ARM/AArch64: `upgradeArmOrAarch64IntrinsicFunction`.
  - NVPTX/NVVM: `shouldUpgradeNVPTX*`, BF16/shared-cluster/TMA helpers.
  - RISCV, AMDGCN, Wasm handled inside `upgradeIntrinsicFunction1`.
- Target-specific call expansion helpers:
  - `upgradeX86IntrinsicCall`, `upgradeNVVMIntrinsicCall`, `upgradeAArch64IntrinsicCall`, `upgradeARMIntrinsicCall`, `upgradeAMDGCNIntrinsicCall`.
- Debug migration:
  - `upgradeDbgIntrinsicToDbgRecord`, `unwrapMAVOp`, `unwrapMAVMetadataOp`.
  - Converts old `llvm.dbg.*` calls into `DbgRecord` forms when enabled.
- Metadata/global upgrades:
  - `UpgradeGlobalVariable`: converts old `llvm.global_ctors/dtors` 2-field entries to 3-field entries with null data pointer.
  - `UpgradeTBAANode`: converts scalar TBAA nodes/tags to struct-path-aware format.
  - `UpgradeDebugInfo`: verifies current debug metadata or strips invalid/outdated debug info.
  - `UpgradeNVVMAnnotations`: converts old `nvvm.annotations` metadata into function attributes.
- Pointer/address-space compatibility:
  - `UpgradeBitCastInst`, `UpgradeBitCastExpr`: replace invalid pointer-address-space bitcasts with `ptrtoint`/`inttoptr` through `i64`.
- ARC:
  - `UpgradeInlineAsmString` and `upgradeRetainReleaseMarker` update Objective-C ARC marker syntax from `# marker` style to `; marker`.

**Dependencies:**
- Heavy LLVM IR infrastructure: `Function`, `Module`, `CallBase`, `IRBuilder`, `Intrinsic`, `Constants`, `Attributes`, `Metadata`, `DebugInfoMetadata`, `Verifier`.
- Target intrinsic headers: X86, ARM, AArch64, AMDGPU, NVPTX, RISCV, WebAssembly.
- Target address-space/constants: `AMDGPUAddrSpace.h`, `NVPTXAddrSpace.h`, `NVVMAttributes.h`.
- Utility dependencies: `StringRef`, `StringSwitch`, `Regex`, `MDBuilder`, `TimeProfiler`, `Triple`.
- Uses generated/central intrinsic APIs such as `Intrinsic::getOrInsertDeclaration`, `Intrinsic::remangleIntrinsicFunction`, `Intrinsic::getAttributes`, and `Intrinsic::isSignatureValid`.

**Integration role:**
- Sits at the compatibility boundary for loading old LLVM IR/bitcode into newer LLVM.
- Declaration upgrade first identifies obsolete intrinsic signatures/names and optionally returns a replacement `Function`.
- Call upgrade then rewrites old call sites into new intrinsic calls or equivalent canonical IR instructions.
- Some upgrades intentionally set `NewFn = nullptr`; those require call expansion rather than direct declaration replacement.
- After upgrading, intrinsic attributes are refreshed when the resulting signature is valid.
- Also upgrades module-level constructs that affect ABI/codegen behavior, especially NVVM annotations and global ctor/dtor layouts.

**Risks and sharp edges:**
- Many upgrade paths rely on exact intrinsic name string prefixes and positional operands; typo or signature drift can silently miss an upgrade or hit `llvm_unreachable`.
- Some helpers assume constants for immediates/masks and call `cast<ConstantInt>` directly.
- Several target call upgrades emit fatal errors on unexpected vector widths, suffixes, or malformed signatures.
- Debug upgrade intentionally tolerates malformed metadata until verifier handling, but invalid debug info may be stripped.
- Address-space bitcast upgrade assumes max pointer size of 64 bits because no target data layout is available.
- NVVM annotation migration mutates metadata into attributes and removes upgraded key/value pairs; consumers must understand both old and new forms during transition.
- There is a visible debug print in AArch64 `neon.bfcvtn` handling: `dbgs() << "Trunc: " << *Trunc << "\n";`, which may be accidental diagnostic noise.

**Study notes:**
- The file is best read as two phases: “does this declaration need upgrade?” and “how do old call operands map to new IR?”
- `NewFn == nullptr` is meaningful: it signals that the old intrinsic should be replaced by custom IR or removed.
- X86 dominates the chunk, especially AVX512 mask upgrades, where old target intrinsics are lowered to canonical vector ops plus `select`.
- NVVM handling mixes direct LLVM intrinsic replacements, address-space corrections, BF16 type fixes, atomics, barriers, and metadata-to-attribute migration.
- ARM/AArch64 upgrades focus on renamed intrinsics, predicate-width fixes, BF16 type changes, and SVE tuple/load conversions.
- AMDGCN upgrades canonicalize old atomic intrinsics to `atomicrmw` and repair WMMA argument/signature changes.
- The code prefers preserving call metadata, names, tail-call kind, operand bundles, and attributes where replacement calls are constructed manually.

### Chunk 2: `chunk-50b968dfd8b2-00002-of-00002`

## `sources/llvm-project/llvm/lib/IR/AutoUpgrade.cpp`

This chunk implements IR auto-upgrade logic for legacy LLVM bitcode/IR constructs, mostly converting older metadata, attributes, data layouts, Objective-C runtime calls, and target-specific flags into current representations.

Important visible symbols:

- `UpgradeModuleFlags(Module &M)`: rewrites legacy module flags.
  - Converts PIC/PIE flag behaviors.
  - Normalizes ARM/AArch64 branch protection and return address signing flags from `Error` to `Min`.
  - Cleans Objective-C image info section strings by removing spaces.
  - Splits old packed Objective-C GC/Swift version information into separate Swift module flags.
  - Renames `amdgpu_code_object_version` to `amdhsa_code_object_version`.
  - Adds missing `"Objective-C Class Properties"` for ObjC modules.

- `UpgradeSectionAttributes(Module &M)`: trims spaces in Objective-C category list sections such as `__DATA, __objc_catlist`.

- `UpgradeFunctionAttributes(Function &F)`: upgrades legacy function/callsite attributes.
  - Converts dangling callsite `strictfp` to `nobuiltin`.
  - Removes type-incompatible return/argument attributes.
  - Converts `"implicit-section-name"` into an actual function section.
  - Converts string `"nooutline"` into enum `Attribute::NoOutline`.
  - Normalizes `"uniform-work-group-size"`.
  - Replaces `"amdgpu-unsafe-fp-atomics"` with metadata on floating-point `atomicrmw`.
  - Converts denormal FP string attributes into `DenormalFPEnv`.

- `copyModuleAttrToFunctions(Module &M)`: for ARM, Thumb, and AArch64 modules, copies selected security/protection module flags onto function attributes, then marks module flags with value `2` to indicate propagation occurred.

- `upgradeInstructionLoopAttachment(MDNode &N)`: upgrades old loop metadata tags from `llvm.vectorizer.*` to modern `llvm.loop.vectorize.*`, with special handling for `llvm.vectorizer.unroll` to `llvm.loop.interleave.count`.

- `UpgradeDataLayoutString(StringRef DL, StringRef TT)`: target-specific data layout migration.
  - SPIR/SPIR-V: adds global address space `G1`.
  - LoongArch64/RISC-V64: adds native `i32` support.
  - AMDGPU/AMDGCN: adds globals, non-integral address spaces, pointer layouts for address spaces 7/8/9, and ELF mangling.
  - SystemZ: ensures stack alignment.
  - AArch64/x86: adds special pointer address spaces.
  - SPARC/MIPS64/PPC64/Wasm: inserts `i128` alignment.
  - AIX PPC: inserts `f64:32:64`.
  - x86: adds `i128:128`, and adjusts MSVC 32-bit `f80` alignment.

- `UpgradeAttributes(AttrBuilder &B)`: normalizes attribute builder contents, including frame pointer attributes, `null-pointer-is-valid`, and `uniform-work-group-size`.

- `UpgradeOperandBundles(std::vector<OperandBundleDef> &Bundles)`: drops empty `clang.arc.attachedcall` operand bundles because modern form requires operands.

Dependencies visible in this chunk are LLVM IR core types and utilities: `Module`, `Function`, `CallBase`, `CallInst`, `Attribute`, `AttrBuilder`, `AttributeMask`, `Metadata`, `MDNode`, `MDTuple`, `MDString`, `ConstantAsMetadata`, `ConstantInt`, `Triple`, `Regex`, `StringRef`, `SmallVector`, `SmallString`, `raw_svector_ostream`, and `InstVisitor`.

Integration role: this file sits on the compatibility boundary for old LLVM IR/bitcode. The code is intentionally conservative and target-aware: it rewrites only recognized legacy forms into current canonical IR constructs so later passes can assume modern semantics.

Risks and edge cases:

- Metadata upgrades depend on exact string keys and operand shapes; malformed metadata is mostly skipped.
- Some changes alter ABI-relevant data layout strings, especially pointer address spaces, `i128`, `f80`, and AMDGPU layouts.
- `copyModuleAttrToFunctions` treats module flag value `2` as already propagated and returns early.
- Attribute conversion relies on legacy string values like `"true"`/`"false"`; unexpected strings may be preserved or dropped depending on helper behavior.
- The AMDGPU unsafe FP atomics upgrade only runs when the function body is loaded and non-empty.

Study notes: this chunk is useful for understanding LLVM’s bitcode compatibility strategy. It shows common upgrade patterns: detect legacy string metadata, rewrite to typed attributes or newer metadata, avoid changing malformed input, and encode target-specific historical ABI corrections in `UpgradeDataLayoutString`.
