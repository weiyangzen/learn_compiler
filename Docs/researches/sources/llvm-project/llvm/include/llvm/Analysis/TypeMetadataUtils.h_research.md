# Research: sources/llvm-project/llvm/include/llvm/Analysis/TypeMetadataUtils.h

Source group: `group-006163-537902d015ad`
Grouped report: `Docs/researches/groups/group-006163-537902d015ad_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/TypeMetadataUtils.h`
- **Purpose:** Declares helper functions for devirtualization and type metadata handling, especially around `llvm.type.test`, `llvm.type.checked.load`, and vtable inspection.
- **Important symbols/configuration:** `CfiFunctionLinkage` classifies CFI jumptable linkage needs. `DevirtCallSite` pairs vcall offset with a `CallBase &`. Utility APIs: `findDevirtualizableCallsForTypeTest`, `findDevirtualizableCallsForTypeCheckedLoad`, `getPointerAtOffset`, `getFunctionAtVTableOffset`, `replaceRelativePointerUsersWithZero`.
- **Dependencies:** Small vectors, constants, dominator tree, module/global/function/call IR types.
- **Integration role:** Shared support for passes that do devirtualization, CFI-related transformations, GlobalDCE, and vtable-relative pointer handling.
- **Risks:** The offset-based APIs are ABI-sensitive and rely on exact constant-layout interpretation. The comment documents special handling for “relative pointers” in vtables; mistakes here would misidentify callees or corrupt devirtualization assumptions.
- **Study notes:** `getPointerAtOffset()` is the conceptual centerpiece: it recursively peels aggregates/expressions and recognizes relative-vtable pointer encodings. This is analysis infrastructure, not a pass itself.
