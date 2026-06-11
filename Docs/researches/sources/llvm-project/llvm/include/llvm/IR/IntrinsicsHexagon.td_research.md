# Research: sources/llvm-project/llvm/include/llvm/IR/IntrinsicsHexagon.td

Source group: `group-006208-2d10a96a1458`
Grouped report: `Docs/researches/groups/group-006208-2d10a96a1458_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/IntrinsicsHexagon.td`
- Purpose: Defines `llvm.hexagon.*` intrinsics for Hexagon scalar and HVX operations, including circular/bit-reversed memory access, locked load/store, vector memcpy/set, custom load/store forms, HVX predicated memory ops, multiply helpers, profiling hook, and additional target-specific defs via an included dependency file.
- Important structure:
  - `let TargetPrefix = "hexagon"` establishes naming; base helper classes are `Hexagon_Intrinsic` for GCC/Clang builtin-backed defs and `Hexagon_NonGCC_Intrinsic` for LLVM-only forms.
  - A set of memory-pattern helper classes (`Hexagon_mem_*`) factor common pointer/value/immediate signatures for circular and bit-reversed access intrinsics.
  - Circular addressing and bit-reversed families are split between builtin-shaped defs and “custom” non-GCC forms that return updated pointers or loaded values as tuples.
  - HVX support includes predicated vector loads/stores, pointer-update variants, no-op predicate casts, and “full-precision multiplication” intrinsics returning low/high vector parts together.
  - `include "llvm/IR/IntrinsicsHexagonDep.td"` indicates substantial additional target coverage is delegated elsewhere.
- Dependencies/configuration:
  - Uses the same LLVM TableGen intrinsic framework, with frequent `ClangBuiltin`, `ImmArg`, `NoCapture`, `WriteOnly`, `ReadOnly`, and memory-effect annotations.
  - Locked loads/stores intentionally avoid `DefaultAttrsIntrinsic`; the comment says they are modeled as read/write to block accidental reordering.
  - Deprecated masked vector stores remain defined for compatibility, with comments steering users toward instruction-name-matching intrinsics instead.
- Integration role:
  - Encodes frontend builtin mappings and backend-visible IR hooks for Hexagon addressing modes and HVX operations that do not map cleanly to generic LLVM instructions.
  - Tuple-returning intrinsics are especially important for address-update patterns and composite multiply results that backend is expected to lower appropriately.
- Risks:
  - Memory-effect precision is critical: circular, locked, gather/scatter, and vector store intrinsics can be misoptimized if attributes are wrong.
  - The API surface mixes builtin-backed, LLVM-only, deprecated, and included definitions; tracing usage requires checking whether an intrinsic is canonical or kept for compatibility.
  - Some families differ only by suffixes like `_ai/_pi/_ppu`, `_128B`, `pred/npred`, `nt`; semantic differences are compactly encoded and easy to confuse.
  - The included `IntrinsicsHexagonDep.td` means this file alone is incomplete for full target coverage.
- Study notes:
  - Start with the helper classes; most later defs are concise instantiations of those templates.
  - Comments are useful for the few non-obvious semantic cases: locked memory ordering, frontend-handled builtin arguments, deprecated masked stores, and HVX multiply rationale.
