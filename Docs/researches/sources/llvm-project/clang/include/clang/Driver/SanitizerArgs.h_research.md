# Research: sources/llvm-project/clang/include/clang/Driver/SanitizerArgs.h

Source group: `group-004800-93771277d7f9`
Grouped report: `Docs/researches/groups/group-004800-93771277d7f9_research.md`

## `sources/llvm-project/clang/include/clang/Driver/SanitizerArgs.h`
- Purpose: parses and stores sanitizer-related driver options and exposes derived runtime/linking requirements plus cc1 args.
- Important symbols: `SanitizerArgs` tracks enabled/trapping/recoverable sets, ignorelists/allowlists, coverage settings, mode booleans for ASan/HWASan/MSan/CFI/KCFI/Memtag/Scudo/etc., runtime-linking toggles, PIE/LTO/unwind requirements, and `addArgs(...)`.
- Dependencies/integration: constructed from a `ToolChain` and arg list; queried by toolchains and `CommonArgs` helpers to add runtimes and frontend flags.
- Risks: many interacting booleans and sanitizer-set combinations; behavior may differ by bound architecture and device offload kind.
- Study notes: this is the driver’s normalized sanitizer policy object, not just raw option storage.
