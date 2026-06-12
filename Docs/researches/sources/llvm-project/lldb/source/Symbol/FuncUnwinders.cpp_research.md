# Research: sources/llvm-project/lldb/source/Symbol/FuncUnwinders.cpp

## Purpose
`FuncUnwinders.cpp` manages all unwind-plan candidates for one function range. It lazily asks each available unwind source for plans, caches successes and failures, augments call-site plans when needed, and selects plans for call-site, non-call-site, fast, and architecture-default unwinding.

## Important APIs/data structures
- `FuncUnwinders` stores an `UnwindTable`, function start `Address`, address ranges, cached `UnwindPlan` shared pointers, tried flags, and a recursive mutex.
- `GetUnwindPlanAtCallSite()` selects object-file, symbol-file, debug-frame, eh-frame, compact-unwind, then ARM unwind plans.
- Source-specific getters include object-file CFI, compact unwind, EH frame, debug frame, ARM unwind, symbol-file unwind, assembly unwind, fast unwind, ABI default, and ABI default at function entry.
- Augmented getters copy an existing call-site plan and ask `UnwindAssembly` to add non-call-site/epilogue coverage.
- `CompareUnwindPlansForIdenticalInitialPCLocation()` compares initial CFA and PC save rules across plans.
- `RegisterContextToInfo` adapts a thread register context to `SymbolFile::RegisterInfoResolver`.

## Control flow
Each getter locks the mutex, returns a cached plan when present, returns null after a prior failed attempt, marks its tried flag, and queries the relevant provider from `UnwindTable`, `SymbolFile`, `UnwindAssembly`, or `ABI`. Continuous-function checks restrict sources that cannot handle discontiguous ranges. Non-call-site selection first obtains EH/debug/object, ABI defaults, and assembly plans, then prefers EH frame for a non-standard ABI case when initial PC recovery differs from defaults and assembly. Otherwise it tries symbol-file and augmented debug/EH/object plans before returning assembly. Architecture-specific augmentation for EH/debug frame is limited to x86 cores.

## Dependencies
The file depends on `UnwindTable`, `UnwindPlan`, `ObjectFile`, `CallFrameInfo`, `DWARFCallFrameInfo`, `CompactUnwindInfo`, `ArmUnwindInfo`, `SymbolFile`, `Target`, `Thread`, `Process`, `ABI`, `RegisterContext`, `RegisterNumber`, `UnwindAssembly`, `ArchSpec`, and `AddressRange`.

## Integration points
Stack unwinding uses `FuncUnwinders` as the per-function decision point. It integrates lower-level unwind metadata providers with runtime thread/register state, target ABI defaults, disassembly-based unwind analysis, symbol-file call-frame extensions, and compact/ARM platform unwind formats.

## Risks
Provider ordering is behaviorally important; moving it can change unwinding outcomes. Tried flags cache failures, so transient missing process/thread/provider state may suppress later retries. Several sources only support a single continuous range. Assembly analysis is capped at 10 MB to avoid pathological disassembly. EH/debug augmentation is x86-only. The non-standard ABI heuristic compares only initial PC/CFA rules and may not catch all mismatches. Recursive locking avoids self-deadlock among getters but can hide complex call ordering.

## Test/build signals
Tests should exercise source priority, failure caching, discontiguous ranges, compact/ARM gating, symbol-file register resolution, x86 augmentation, assembly fallback, fast unwind, ABI default creation, non-standard ABI EH preference, and null process/ABI/thread register contexts. Runtime LLDB unwind logs and stack backtrace correctness are primary behavioral signals.
