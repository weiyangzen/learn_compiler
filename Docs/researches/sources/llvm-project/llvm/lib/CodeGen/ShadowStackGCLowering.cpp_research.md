# Research: sources/llvm-project/llvm/lib/CodeGen/ShadowStackGCLowering.cpp

Source group: `group-006312-6fb76c0ee65c`
Grouped report: `Docs/researches/groups/group-006312-6fb76c0ee65c_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/ShadowStackGCLowering.cpp`
Purpose: lowers `llvm.gcroot` for functions using GC strategy `"shadow-stack"` into an explicit stack frame object plus linked-list push/pop on `llvm_gc_root_chain`.

Important symbols/config:
- `ShadowStackGCLoweringImpl`: module init plus per-function rewrite state (`Head`, `FrameMapTy`, `Roots`, `RootOffsets`).
- `doInitialization`: activates only if some function has `F.getGC() == "shadow-stack"`, builds abstract `gc_map` type, creates/repairs global `llvm_gc_root_chain`.
- `CollectRoots`: gathers `Intrinsic::gcroot` calls and orders metadata-bearing roots first so `FrameMap::Meta` can be truncated.
- `ComputeFrameLayout`: computes byte offsets for `[next ptr | map ptr | roots...]`, requiring fixed-size allocas.
- `GetFrameMap`: emits per-function constant global `__gc_<func>` describing frame size and root metadata count.
- `runOnFunction`: allocates a byte-array frame, stores map pointer, rewires root allocas to byte offsets, zeroes padding, pushes frame at entry, pops it on every escaping exit via `EscapeEnumerator`.

Dependencies/integration:
- Uses IR-level APIs, `DataLayout`, `DomTreeUpdater`, `CollectorMetadataAnalysis`, `EscapeEnumerator`.
- Provides both legacy `FunctionPass` and new PM `ShadowStackGCLoweringPass`.
- Preserves dominator info when possible.

Risks:
- Replaces original root allocas with raw pointer arithmetic into an `i8[]` frame; correctness depends on computed offsets/alignment and on consumers tolerating opaque-pointer slot addresses.
- Fatal error for variable-sized or scalable allocas referenced by `gcroot`.
- Appends globals during transformation; code comments note historical pass-pipeline concerns.

Study notes:
- Key semantic change is from “one alloca per root” to “single packed shadow frame”.
- Metadata truncation means null trailing metadata is intentionally omitted from the emitted frame map.
- Padding is explicitly zeroed for deterministic frame contents, not just semantic necessity.
