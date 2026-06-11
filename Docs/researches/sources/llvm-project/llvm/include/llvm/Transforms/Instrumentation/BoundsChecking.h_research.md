# Research: sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/BoundsChecking.h

Source group: `group-006244-73838c58387e`
Grouped report: `Docs/researches/groups/group-006244-73838c58387e_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/BoundsChecking.h`
- Purpose: required function pass that instruments loads/stores/memory intrinsics with runtime bounds checks.
- Important symbols: `BoundsCheckingPass::Options`, nested `Options::Runtime` (`MinRuntime`, `MayReturn`, `HandlerPreserveAllRegs`), optional `Rt` meaning “use runtime” vs trap, `Merge`, optional `GuardKind`.
- Dependencies/integration: function-level instrumentation pass; target triple include hints at target-sensitive lowering/policy.
- Risks/study notes: options expose an important semantic split between trap-only and runtime-callback modes. `GuardKind` ties into `allow_ubsan_check`, so this can integrate with sanitizer-style guarded instrumentation.
