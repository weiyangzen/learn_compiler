# Research: sources/llvm-project/llvm/lib/Analysis/TypeMetadataUtils.cpp

Source group: `group-006261-92631fff874d`
Grouped report: `Docs/researches/groups/group-006261-92631fff874d_research.md`

## `sources/llvm-project/llvm/lib/Analysis/TypeMetadataUtils.cpp`
Purpose: Utility code for devirtualization and type metadata handling, especially around `llvm.type.test`, `llvm.type.checked.load`, and vtable slot discovery.

Important symbols/configuration:
- `findCallsAtConstantOffset`: recursively follows uses of a function pointer candidate, collecting dominated indirect call sites at a known offset.
- `findLoadCallsAtConstantOffset`: traces from a vptr through bitcasts, loads, constant-index GEPs, and `llvm.load_relative`.
- `findDevirtualizableCallsForTypeTest`: gathers `llvm.assume` users of a type test, then searches for dominated virtual calls reachable from the tested pointer.
- `findDevirtualizableCallsForTypeCheckedLoad`: unpacks `{ptr,pred}`-style intrinsic results, classifies uses, and discovers call sites from the loaded pointer.
- `getPointerAtOffset`: recursively interprets constant initializers and some relative-pointer encodings to recover a pointer stored at a byte offset.
- `getFunctionAtVTableOffset`: resolves a vtable slot to a `Function` or aliased `Function`.
- `replaceRelativePointerUsersWithZero`: rewrites relative-pointer constant-expression users to zero, presumably to neutralize slot contents.

Dependencies:
- IR instruction hierarchy: `Instructions.h`, `IntrinsicInst.h`.
- Dominance reasoning: `DominatorTree`.
- Module `DataLayout` for GEP and aggregate offset computation.
- Constant forms including `DSOLocalEquivalent`, `ConstantExpr`, structs, arrays, aliases.

Integration role:
- Feeds devirtualization and whole-program type metadata consumers with concrete call-site and vtable-slot facts.
- Connects type test / checked-load intrinsics to actual indirect-call uses under dominance constraints.
- Provides low-level constant-initializer decoding needed by metadata-driven virtual dispatch optimization.

Risks:
- Only constant offsets are handled; non-constant checked-load offsets mark `HasNonCallUses` and stop precision.
- Dominance filtering is essential to avoid mis-associating shared vptr uses after inlining or ICP; mistakes here would be unsound.
- `getPointerAtOffset` supports only a narrow relative-pointer expression subset (`PtrToInt`, `Trunc`, `Sub`, GEP stripping); unsupported encodings return `nullptr`.
- `replaceRelativePointerUserWithZero` is intentionally pattern-specific and silently skips unmatched users.

Study notes:
- The devirtualization search is use-driven, not CFG-search-driven: it walks SSA users from the tested/loaded pointer outward.
- `TopLevelGlobal` is a safety anchor for relative-pointer decoding so subtraction operands must point back into the same global.
- Loaded pointer extraction from `type_checked_load` depends on `extractvalue` index `0`, predicate on index `1`.
