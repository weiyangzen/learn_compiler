# Research: sources/llvm-project/llvm/lib/CodeGen/AtomicExpandPass.cpp

Source group: `group-006274-0eeea2220f69`
Grouped report: `Docs/researches/groups/group-006274-0eeea2220f69_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/AtomicExpandPass.cpp`
- **Purpose:** Lowers IR-level atomic operations into target-preferred forms: native atomics with fence adjustment, LL/SC loops, cmpxchg loops, masked/bit-test/custom intrinsics, widened integer forms, or `__atomic_*` libcalls.
- **Core structures:** `AtomicExpandImpl` owns the transformation logic; `ReplacementIRBuilder` preserves debug/safe metadata (`dbg`, aliasing, MMRA, some AMDGPU tags) while recreating instructions. Legacy and new-PM pass wrappers both delegate to `AtomicExpandImpl::run`.
- **Expansion strategy:** `processAtomicInstr` dispatches by instruction kind (`LoadInst`, `StoreInst`, `AtomicRMWInst`, `AtomicCmpXchgInst`). Each path first checks target size/alignment support, optionally casts to integer types, possibly splits ordering with explicit fences, then expands via TLI hooks or libcalls.
- **Important helpers/config:** `atomicSizeSupported`, `handleUnsupportedAtomicSize`, `tryInsertFencesForAtomic`, `insertRMWLLSCLoop`, `insertRMWCmpXchgLoop`, `expandPartwordAtomicRMW`, `expandPartwordCmpXchg`, and `expandAtomicOpToLibcall` contain most of the nontrivial lowering mechanics.
- **Dependencies/integration:** Heavily target-driven through `TargetLowering`/`TargetLoweringBase`, `LibcallLoweringModuleAnalysis`, `TargetPassConfig`, and `TargetMachine`. Uses IR utilities like `buildAtomicRMWValue`, `lowerAtomicRMWInst`, `lowerAtomicCmpXchgInst`, branch-weight metadata helpers, and C ABI atomic ordering conversion.
- **Behavioral edges/risks:** Correctness depends on many target hooks being consistent: min cmpxchg width, fence insertion policy, whether atomic emulation loops need atomic initial loads, custom intrinsic emitters, and libcall availability. Partword masking logic is subtle around endianness, alignment, pointer masking, and signed min/max extension. Error handling can replace unsupported atomics with poison after emitting an IR error.
- **Study notes:** The file is easiest to follow by grouping into five themes: fence splitting, integer casting, LL/SC loops, cmpxchg-loop lowering, and libcall fallback. The large comments above cmpxchg/LLSC expansions are effectively executable design docs and worth reading alongside the corresponding CFG-building code.
