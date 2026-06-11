# Research: sources/llvm-project/llvm/lib/CodeGen/SafeStack.cpp

Source group: `group-006302-8067bb8e4224`
Grouped report: `Docs/researches/groups/group-006302-8067bb8e4224_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/SafeStack.cpp`
- Purpose: implements SafeStack IR transformation by separating provably safe stack objects from unsafe ones, explicitly allocating/managing the unsafe stack through runtime/target hooks.
- Important symbols: `IsSafeStackAlloca` performs use-graph safety classification; `findInsts` collects unsafe static/dynamic allocas, byval args, returns, and restore points; `moveStaticAllocasToUnsafeStack`, `createStackRestorePoints`, and `moveDynamicAllocasToUnsafeStack` rewrite stack usage; `TryInlinePointerAddress` opportunistically inlines unsafe-stack-pointer accessor calls.
- Dependencies/configuration: heavy use of `TargetLoweringBase`, `LibcallLoweringInfo`, `ScalarEvolution`, `DomTreeUpdater`, `StackLifetime`, debug info rewriting helpers, and runtime libcalls. Hidden flags `safestack-use-pointer-address` and `safe-stack-coloring` change implementation strategy.
- Integration role: function pass for both PMs; runs only on functions with `Attribute::SafeStack`, emits stack protector checks for protected functions, updates `unsafe_stack_ptr` on entry/exit/restore points, and annotates frame size metadata.
- Risks: safety analysis is conservative but local; escaping/stored pointers, unknown memintrinsics, scalable accesses, returns, setjmp/landingpad paths, and `gcroot` all force unsafe behavior or fatal errors. The transform also rewrites debug metadata and lifetime markers, so mismatches can affect debuggability.
- Study notes: read it in three phases: classify objects, lay out/rewrite unsafe static frame, then rewrite dynamic allocas and restore semantics. `ScalarEvolution` range checks are the core proof mechanism for “safe” accesses.
