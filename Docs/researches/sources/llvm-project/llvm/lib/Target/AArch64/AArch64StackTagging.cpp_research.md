# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64StackTagging.cpp

Source group: `group-006420-0d068497feda`
Grouped report: `Docs/researches/groups/group-006420-0d068497feda_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64StackTagging.cpp`
Purpose: IR-level `FunctionPass` that instruments stack allocas for AArch64 MTE-style stack tagging when a function has `Attribute::SanitizeMemTag`.

Important symbols/configuration:
- Hidden flags control behavior: `stack-tagging-merge-init`, `stack-tagging-use-stack-safety`, `stack-tagging-merge-init-scan-limit`, `stack-tagging-merge-init-size-limit`, `stack-tagging-record-stack-history`.
- `kTagGranuleSize = Align(16)` hard-codes tag granularity.
- `InitializerBuilder` merges simple stores/memsets into tagged initialization using `aarch64_settag`, `aarch64_settag_zero`, and `aarch64_stgp`.
- `insertBaseTaggedPointer()` emits `aarch64_irg_sp`, optionally records stack history in a Darwin/Android TLS ring buffer, and produces the base tagged pointer.
- `runOnFunction()` builds `memtag::StackInfo`, rewrites interesting allocas to `aarch64_tagp`, inserts tag/untag calls, and annotates debug records.

Dependencies/integration:
- Depends on LLVM IR analyses: `AAResults`, `DominatorTree`, `PostDominatorTree`, `LoopInfo`, `OptimizationRemarkEmitter`, optional `StackSafetyGlobalInfo`.
- Uses `memtag::*` helpers from `MemoryTaggingSupport.h`.
- Integrated from the AArch64 target pipeline as an IR pass before instruction selection.

Risks:
- Explicit FIXME: no MTE-extension capability check in this file.
- Initializer merging only runs for little-endian targets, small allocas, non-`optnone` functions, and within a scan window; otherwise it falls back.
- `collectInitializers()` bails on non-simple/unknown memory effects, so behavior is intentionally conservative.
- `return_twice` handling degrades to tag-at-entry / untag-at-all-returns and deletes lifetime intrinsics, which changes lifetime structure.
- Stack history recording is target/OS-specific and hidden behind defaults/flags.

Study notes:
- Read `InitializerBuilder::generate()` first; it explains how zero, undef, and paired 8-byte stores become tag-aware initialization calls.
- The pass has two lifetime modes: “standard lifetime” using `lifetime.start/end`, and fallback whole-function tagging when lifetime analysis is unsafe.
