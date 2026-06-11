# Research: sources/llvm-project/llvm/lib/CodeGen/SjLjEHPrepare.cpp

Source group: `group-006312-6fb76c0ee65c`
Grouped report: `Docs/researches/groups/group-006312-6fb76c0ee65c_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/SjLjEHPrepare.cpp`
Purpose: prepares IR for setjmp/longjmp-style exception handling by building per-function context, annotating call sites, and making unwind-live values spillable.

Important symbols/config:
- `SjLjEHPrepareImpl` caches the function-context struct layout and required runtime/intrinsic declarations.
- `doInitialization`: defines `FunctionContextTy` with fields for previous context, call-site number, exception data, personality, LSDA, and jmpbuf.
- `setupEntryBlockAndCallSites`: main transformation; collects invokes/returns/lpads, lowers args and unwind-live registers, allocates `fn_context`, stores personality/LSDA/frame/stack pointers, calls setup intrinsics, registers/unregisters context, and marks call sites.
- `insertCallSiteStore`: writes volatile call-site IDs into context field 1.
- `substituteLPadValues`/`setupFunctionContext`: replace `landingpad` result extraction with loads from SjLj exception data slots.
- `lowerIncomingArguments`: inserts no-op `select true, %arg, poison` copies so formal args are not live-out of entry.
- `lowerAcrossUnwindEdges`: demotes registers/PHIs live across unwind destinations to stack.

Dependencies/integration:
- Depends on target `SjLjDataSize`, EH intrinsics (`eh_sjlj_*`), `frameaddress`, `stacksave`, `stackrestore`, and runtime APIs `_Unwind_SjLj_Register/_Unregister`.
- Works at IR level before backend lowering; interacts with later DWARF/EH emission via explicit call-site markers.

Risks:
- Spill strategy is deliberately coarse: `DemoteRegToStack` reloads everywhere, not just on unwind paths.
- Volatile stores are used heavily for runtime-visible context fields; backend must preserve them.
- Functions without invokes are skipped entirely.
- Correctness assumes landing pad exception data lives in `__data[0/1]` with selector truncation to `i32`.

Study notes:
- This pass does not directly delete invokes here; instead it prepares surrounding state so backend SjLj lowering has the required metadata and stack materialization.
- Watch the distinction between IR-visible control flow and runtime unwinder-visible context updates.
- The `select` trick in `lowerIncomingArguments` is a useful pattern for creating a real SSA use/def boundary without semantic change.
