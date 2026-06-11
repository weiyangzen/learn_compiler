# Research: sources/llvm-project/llvm/lib/IR/ValueSymbolTable.cpp

Source group: `group-006353-94cf3a968202`
Grouped report: `Docs/researches/groups/group-006353-94cf3a968202_research.md`

## `sources/llvm-project/llvm/lib/IR/ValueSymbolTable.cpp`
Purpose: implements the name-to-`Value` symbol table used by modules/functions for named IR objects.

Important symbols/configuration:
- Destructor asserts the table is empty in debug builds.
- `makeUniqueName`: collision resolver using incrementing `LastUnique`; appends `.` except on NVPTX where PTX identifier rules forbid it.
- `reinsertValue`: inserts existing named value or renames on conflict.
- `removeValueName`, `createValueName`, debug `dump`.

Dependencies:
- `Value`, `GlobalValue`, `Module`, target triple parsing for NVPTX special case.
- Underlying `vmap` and `ValueName` ownership.

Integration role:
- Central authority for uniquing visible IR names inside a given symbol scope.
- Supports rename-on-insert semantics used by `Value::setName`, list-trait transfers, and parent changes.

Risks:
- Requested names are not stable under collision; callers must tolerate renaming.
- Max-name-size truncation can cause more collisions and repeated retries.
- NVPTX target-specific naming behavior changes ABI-demangling friendliness by design.

Study notes:
- This is about name hygiene, not semantic identity. LLVM values remain pointer-identity objects even when names change.
