# Research: sources/llvm-project/llvm/lib/IR/Statepoint.cpp

Source group: `group-006353-94cf3a968202`
Grouped report: `Docs/researches/groups/group-006353-94cf3a968202_research.md`

## `sources/llvm-project/llvm/lib/IR/Statepoint.cpp`
Purpose: tiny utility layer for recognizing and decoding statepoint-related function attributes.

Important symbols/configuration:
- `isStatepointDirectiveAttr(Attribute)`: identifies `"statepoint-id"` and `"statepoint-num-patch-bytes"`.
- `parseStatepointDirectivesFromAttrs(AttributeList)`: parses those string attributes into `StatepointDirectives`.

Dependencies:
- `llvm/IR/Statepoint.h` definitions for `StatepointDirectives`.
- Attribute parsing through `AttributeList::getFnAttr` and integer decoding from strings.

Integration role:
- Bridges textual function attributes into structured statepoint metadata consumed elsewhere in IR/statepoint lowering.

Risks:
- Silent fallback on parse failure: malformed strings simply leave default fields unset.
- Only function attributes are inspected; no validation beyond integer parse.

Study notes:
- This file is intentionally narrow; the interesting contract is the attribute spelling and numeric encoding.
