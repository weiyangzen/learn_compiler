# Research: sources/llvm-project/clang/lib/CodeGen/CGObjCMacConstantLiteralUtil.h

Source group: `group-004883-6976c1480344`
Grouped report: `Docs/researches/groups/group-004883-6976c1480344_research.md`

## `sources/llvm-project/clang/lib/CodeGen/CGObjCMacConstantLiteralUtil.h`
- **Purpose:** Mac ObjC codegen helper types for ABI-sensitive constant literal lowering, specifically `NSNumber`-like dedup keys and deterministic `NSDictionary` element ordering for `-fobjc-constant-literals`.
- **Important symbols/configuration:** `NSConstantNumberMapInfo` models DenseMap keys across integer and floating literals, preserving canonical type (`CanQualType`) plus value (`APSInt`/`APFloat`). `NSDictionaryBuilder` optionally sorts dictionary entries via `Options::Sorted`, using stable index sorting against Objective-C string literal keys.
- **Dependencies:** Pulls in ObjC runtime codegen declarations, ObjC AST literal nodes, LLVM `APSInt`/`APFloat`, `DenseMapInfo`, `SmallVector`, and `llvm::Constant*` pairs supplied by surrounding codegen.
- **Integration role:** This is a utility layer rather than a full runtime implementation. `DenseMapInfo<NSConstantNumberMapInfo>` specialization lets higher-level code cache/reuse emitted constant numbers. `NSDictionaryBuilder` prepares key/value constant arrays in a runtime-friendly order to improve link-time dedup and Foundation runtime lookup behavior.
- **Risks:** `getHashValue()` visibly hashes the `QualType` tombstone key instead of the stored `QType`, which would collapse type-sensitive hashing if used as written. Integer/float hashing truncates to `unsigned` via `getZExtValue()`, so large values degrade hash quality. Sorting assumes every key is an `ObjCStringLiteral`; non-constant keys hit `llvm_unreachable`, so callers must pre-filter exactly as expected.
- **Study notes:** Equality is stricter than numeric equivalence: integer comparison uses `APSInt::isSameValue`, while floats use `bitwiseIsEqual`, preserving `-0`, `NaN`, and infinities as ABI-relevant distinctions. `NSDictionaryBuilder` sorts only by source string bytes, not locale or selector semantics.
