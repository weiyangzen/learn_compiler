# Research: sources/llvm-project/llvm/lib/IR/Verifier.cpp

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/lib/IR/Verifier.cpp`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/IR/Verifier.cpp/chunk-6026cb9341a3-00001-of-00002_research.md` |
| 2 | 262144-335425 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/IR/Verifier.cpp/chunk-6026cb9341a3-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-6026cb9341a3-00001-of-00002`

## `sources/llvm-project/llvm/lib/IR/Verifier.cpp`

Partial view of LLVM IR verifier implementation, covering module/function setup, global/module/debug metadata checks, many instruction validators, call/intrinsic validation, EH rules, attributes, and metadata attachment rules. Its purpose is to reject malformed LLVM IR early, with diagnostics printed through `VerifierSupport`.

Important symbols:
- `VerifyNoAliasScopeDomination`: hidden `cl::opt` controlling stricter noalias scope declaration domination checks.
- `llvm::VerifierSupport`: diagnostic/state helper holding `ModuleSlotTracker`, target triple, `DataLayout`, `LLVMContext`, and broken/debug-info flags.
- `Verifier : InstVisitor<Verifier>, VerifierSupport`: main visitor with caches for dominance, metadata, debug info, funclets, constants, attributes, frame escape/recover, convergence, TBAA, and noalias declarations.
- `Check` / `CheckDI`: local macros that record verifier failures and return from the current check.
- `Verifier::verify(const Function&)`: validates terminators first, recomputes a local `DominatorTree`, initializes `ConvergenceVerifier`, visits the function, checks sibling funclet unwinds and noalias declarations.
- `Verifier::verify()`: module-level verifier pass for deopt declarations, frame recovery, globals, aliases, ifuncs, named metadata, comdats, module flags, idents, command lines, errno TBAA, compile units, and deopt calling conventions.
- `visitInstruction`: generic instruction invariant hub: parent/basic-block membership, self-reference restrictions, operand type legality, dominance, cross-module references, metadata attachment validation, debug location validation.
- `visitCallBase` / `visitIntrinsicCall`: core call validation, including signatures, attributes, operand bundles, inline asm, intrinsic signature/name consistency, GC statepoints, coroutine intrinsics, preallocated calls, ptrauth/kcfi bundles, and debug-location expectations for inlinable calls.

Visible dependency profile is broad LLVM IR infrastructure: `Function`, `Module`, `Instruction`, `Attributes`, `Metadata`, `DebugInfoMetadata`, `DominatorTree`, `DataLayout`, `IntrinsicInst`, `Statepoint`, `ConvergenceVerifier`, `TBAAVerifier`, target intrinsic headers, DWARF constants, profile metadata utilities, coroutines, AMDGPU address spaces, and support utilities. This file is tightly coupled to LLVM IR semantics and ABI-sensitive rules such as calling conventions, parameter ABI attributes, pointer authentication module flags/constants, GC statepoint layout, EH funclet structure, and target-specific restrictions.

Configuration and module rules visible here:
- Module flags must have valid behavior/value shapes; `require` flags are checked after all flags are scanned.
- AArch64 ptrauth ABI module flags `aarch64-elf-pauthabi-platform` and `aarch64-elf-pauthabi-version` must appear together.
- Named metadata `llvm.ident`, `llvm.commandline`, `llvm.errno.tbaa`, and `llvm.dbg.cu` have specialized shape checks.
- `llvm.global_ctors` / `llvm.global_dtors` require appending linkage and a 3-field element form.
- `llvm.used` / `llvm.compiler.used` must contain named globals/functions/aliases.
- `require-logical-pointer` module flag disallows visible non-logical `getelementptr` and `alloca` when set.

Major validation areas in this chunk:
- Global values: linkage, comdat restrictions, dllimport/dllexport visibility, associated/ref/absolute-symbol metadata, cross-module uses.
- Globals/aliases/ifuncs: initializer type/size, scalable/target extension type bans, alias cycle prevention, ifunc resolver definition/type constraints.
- Debug metadata: many `DI*` node tag/type/scope constraints, distinctness requirements, compile-unit membership, retained-node consistency, checksum format, fragment checks through visible call sites.
- Attributes: param/return/function applicability, incompatible combinations, type incompatibility, `byval`/`byref`/`inalloca`/`preallocated` sizing, `vscale_range`, allocation-family/variant attributes, AArch64 SME/ZA/ZT0 mutual exclusion, target feature string format.
- Control flow: terminator placement, entry block predecessor ban, PHI predecessor/value matching, dominance of instruction operands.
- Memory and atomics: load/store pointer and sized-type requirements, atomic ordering constraints, atomic access size power-of-two and byte-size rules, alloca address-space rules on AMDGPU.
- EH: landingpad/catchpad/cleanuppad/catchswitch placement, personality requirements, legal unwind predecessors, funclet nesting/unwind consistency, sibling funclet cycle detection.
- Calls: exact argument matching, vararg attribute checks, swifterror provenance, preallocated operand-bundle rules, musttail restrictions, inline asm constraints, callbr limitations.
- Metadata attachments: `!range`, `!nofpclass`, `!noalias.addrspace`, `!nonnull`, `!dereferenceable`, `!nofree`, TBAA, alias scopes, access groups, `!prof`, memprof/callsite/callee_type, `!DIAssignID`, MMRA, annotation, captures, alloc token, inline history.

Risks and maintenance notes:
- This file encodes many IR invariants manually; changes to IR syntax, attributes, metadata kinds, intrinsics, target ABI flags, or debug-info representation often require verifier updates here.
- Several checks rely on `DataLayout`; malformed or surprising layouts can affect size/address-space validation.
- The verifier intentionally separates debug-info breakage via `BrokenDebugInfo`; callers can choose whether broken debug info is fatal.
- Recursion/graph traversal is guarded with visited sets for metadata, constants, global uses, and funclets; new recursive structures need similar care.
- `Check` returns from the current validator, so later diagnostics in the same routine may be suppressed after the first failure.
- The chunk ends mid-`masked_store` intrinsic handling, so later intrinsic checks, pass wrappers, public APIs, and remaining noalias/constrained/VP logic are not visible here.

Study notes:
- Start with `Verifier::verify(Function)` and `visitInstruction`; they explain the verifier’s traversal and generic invariants.
- Attribute validation is centralized in `verifyParameterAttrs` and `verifyFunctionAttrs`; call and function paths both reuse it with different intrinsic/inline-asm context.
- Debug info verification is extensive and uses `CheckDI`; distinguish recoverable debug-info failures from hard IR failures.
- EH correctness is split across pad-specific visitors, `visitEHPadPredecessors`, `visitFuncletPadInst`, and `verifySiblingFuncletUnwinds`.
- Intrinsic validation is mostly table-signature based first, then special-cased by `Intrinsic::ID` for semantic constraints not expressible in intrinsic definitions.

### Chunk 2: `chunk-6026cb9341a3-00002-of-00002`

## `sources/llvm-project/llvm/lib/IR/Verifier.cpp`

This chunk implements late `Verifier` checks for LLVM IR intrinsics, debug records, TBAA metadata, and the public verifier pass interfaces. It is validation code: it rejects malformed IR, malformed debug info, invalid intrinsic argument shapes, invalid metadata, and pass-manager integration errors before later LLVM stages rely on invariants.

Important symbols and responsibilities:

- `Verifier::visitIntrinsicCall` logic is visible through the large intrinsic `switch`, enforcing per-intrinsic invariants for:
  - deopt/guard operand bundles and return placement
  - vector reductions, VP intrinsics, matrix intrinsics, scalable vector insert/extract/splice
  - target intrinsics for AArch64, ARM, AMDGPU, NVVM
  - pointer/address-space-sensitive intrinsics such as `ptrmask`, `thread_pointer`, `threadlocal_address`, `lifetime_start/end`, `sponentry`
  - structured pointer intrinsics: `structured_gep`, `structured_alloca`
- `getSubprogram()` safely walks debug local scopes without triggering normal metadata assertions.
- `Verifier::visit(DbgLabelRecord&)` checks `#dbg_label` label type, `!dbg` location, and subprogram consistency.
- `Verifier::visit(DbgVariableRecord&)` validates new debug variable records: location metadata, variable metadata, expression metadata, assign IDs, assignment-address metadata, same-function assignment links, variable type references, `DILocation`, and argument debug-info consistency.
- `Verifier::visitVPIntrinsic()` validates VP casts, VP comparisons, `vp.is.fpclass`, and `experimental_vp_splice`.
- `Verifier::visitConstrainedFPIntrinsic()` checks constrained FP operand counts, rounding/exception metadata, predicate validity, vector support, and cast result/operand type relationships.
- `verifyFragmentExpression()`, `verifyFnArgs()`, and `verifyNotEntryValue()` enforce debug-expression fragment bounds, duplicate argument debug-info rules, and restrictions on entry values.
- `verifyCompileUnits()` ensures visited `DICompileUnit`s are listed in `llvm.dbg.cu`, except when ODR debug type uniquing is active.
- `verifyDeoptimizeCallingConvs()` requires all `llvm.experimental.deoptimize` declarations to share a calling convention.
- `verifyAttachedCallBundle()` validates Objective-C ARC `clang.arc.attachedcall` operand bundles.
- `verifyNoAliasScopeDecl()` validates `llvm.experimental.noalias.scope.decl` metadata shape and optionally checks domination between declarations of the same scope.
- Public APIs and pass integration:
  - `llvm::verifyFunction`
  - `llvm::verifyModule`
  - legacy `VerifierLegacyPass`
  - `llvm::createVerifierPass`
  - new pass-manager `VerifierAnalysis`
  - new pass-manager `VerifierPass`

Dependencies visible in the chunk include LLVM IR core types (`Function`, `Module`, `CallBase`, `Instruction`, `BasicBlock`, `Type`, `VectorType`, `FixedVectorType`), debug metadata types (`DILocation`, `DISubprogram`, `DILocalVariable`, `DIExpression`, `DIAssignID`), intrinsic helpers (`IntrinsicInst`, `VPIntrinsic`, `ConstrainedFPIntrinsic`), EH funclet utilities (`colorEHFunclets`, `classifyEHPersonality`), dominance (`DT.dominates`), metadata utilities (`MetadataAsValue`, `MDNode`, `MDString`, `mdconst`), and target-specific constants/helpers for AMDGPU address spaces and formats.

Integration role:

- This file is a central gatekeeper for LLVM IR validity.
- Frontends, optimization passes, and target-specific lowering depend on these checks to catch invalid IR before assumptions become backend crashes or silent miscompiles.
- It bridges both pass managers: legacy `FunctionPass` and new `VerifierAnalysis`/`VerifierPass`.
- It also validates ABI-sensitive target intrinsics, especially AMDGPU calling conventions/register attributes and Objective-C ARC call bundle semantics.

Risks and sharp edges:

- Many checks use `cast<>` after relying on intrinsic signatures or parser guarantees; malformed IR outside those assumptions may assert before producing a verifier diagnostic.
- Some checks are intentionally compatibility-limited, such as allowing artificial debug variables to bypass fragment bounds.
- `verifyNoAliasScopeDecl()` sorts by metadata pointer, with a TODO noting nondeterministic error messages.
- Debug validation often returns early when prerequisite metadata is already broken, so one malformed node can hide downstream diagnostics.
- Target intrinsic checks encode exact numeric constraints; changes to target intrinsic definitions must keep verifier logic synchronized.

Study notes:

- Read this chunk as invariant documentation for LLVM IR intrinsics and metadata.
- The verifier distinguishes normal IR errors from broken debug info through `Check` vs `CheckDI`, and `verifyModule()` can report debug breakage separately through `BrokenDebugInfo`.
- The public verifier APIs return `true` when broken, despite the `verify*` naming; the comments call out this inverted convention.
- TBAA verification here rejects old-style TBAA and requires struct-path TBAA, then walks base/access paths while checking offsets, scalar nodes, cycles, bit widths, access sizes, and immutability flags.
