# Research: sources/llvm-project/clang/lib/Lex/PPConditionalDirectiveRecord.cpp

Source group: `group-004947-a52749ea9cad`
Grouped report: `Docs/researches/groups/group-004947-a52749ea9cad_research.md`

## `sources/llvm-project/clang/lib/Lex/PPConditionalDirectiveRecord.cpp`
Purpose: records locations and nesting regions of preprocessor conditional directives so later queries can determine whether source ranges intersect conditional regions and which conditional region contains a location.

Important symbols and behavior:
- Constructor seeds `CondDirectiveStack` with an empty `SourceLocation`, providing a root region.
- `addCondDirectiveLoc` appends directive records unless they are in system headers, and asserts monotonic source ordering.
- Query APIs:
  - `rangeIntersectsConditionalDirective` lower/upper-bounds into sorted directive locations and compares enclosing region markers.
  - `findConditionalDirectiveRegionLoc` returns the region location containing a given source location.
- Callback handlers (`If`, `Ifdef`, `Ifndef`, `Elif`, `Elifdef`, `Elifndef`, `Else`, `Endif`) update both the location list and the active region stack.
  - entering directives push current location;
  - `elif`/`else` replace the current region head;
  - `endif` records then pops.
- `getTotalMemory` reports allocated capacity footprint for the directive-location vector.

Dependencies:
- Uses `SourceManager` ordering queries and LLVM capacity helpers.
- Intended to be registered as a `PPCallbacks`-style observer for conditional directives.

Integration role:
- Supports tools/features needing structural knowledge of conditional-compilation regions, likely for refactoring, indexing, or diagnostics.

Risks:
- Assumes callbacks arrive in strict translation-unit order.
- Ignores system-header directives by design; consumers must know this is partial coverage.
- Region tracking uses stack discipline; missed callbacks or mismatch would corrupt later queries.

Study notes:
- The key abstraction is not just directive locations, but each directive’s associated “region loc” from the active nesting stack.
- Reading `rangeIntersectsConditionalDirective` alongside the mutation callbacks makes the data structure clearer.
