# Research: sources/llvm-project/llvm/lib/Target/AArch64/GISel/AArch64GlobalISelUtils.h

Source group: `group-006423-c59d32b13067`
Grouped report: `Docs/researches/groups/group-006423-c59d32b13067_research.md`

## `sources/llvm-project/llvm/lib/Target/AArch64/GISel/AArch64GlobalISelUtils.h`
- Declares the AArch64 GISel helper namespace and keeps the API narrow and reusable.
- Key declarations mirror the `.cpp`: arithmetic-immediate legality check, vector splat queries, CMN matcher, `G_BZERO` rewrite hook, pointer-auth discriminator extraction, and scalar/vector FP predicate to `AArch64CC` mappings.
- Includes `AArch64AddressingModes.h` and `AArch64BaseInfo.h`, showing these helpers are expected to operate at the target-encoding/condcode level, not just generic GISel IR.
- Study note: `constexpr bool isLegalArithImmed` is a compact encoding rule worth remembering; many immediate-folding decisions elsewhere should line up with this predicate.
