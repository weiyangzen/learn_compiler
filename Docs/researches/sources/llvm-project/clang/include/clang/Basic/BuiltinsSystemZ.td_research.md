# Research: sources/llvm-project/clang/include/clang/Basic/BuiltinsSystemZ.td

Source group: `group-004786-f84bad7c458e`
Grouped report: `Docs/researches/groups/group-004786-f84bad7c458e_research.md`

## `sources/llvm-project/clang/include/clang/Basic/BuiltinsSystemZ.td`
- Purpose: TableGen source for Clang’s SystemZ builtin catalog. It defines target-specific builtin names, prototypes, required prefixes, attributes, and CPU feature gates.
- Important symbols/configuration:
  - `include "clang/Basic/BuiltinsBase.td"` pulls in the common builtin schema.
  - `SystemZPrefix` fixes the default user-visible prefix to `__builtin_s390_`.
  - `SystemZTargetBuiltin` and `SystemZNoPrefixTargetBuiltin` are the local wrappers that set `Spellings`, `Prototype`, and optionally `RequiredNamePrefix`.
  - `let Features = ...` gates groups on target facilities such as `transactional-execution`, `vector`, `vector-enhancements-{1,2,3}`, `nnp-assist`, and `miscellaneous-extensions-4`.
  - `let Attributes = ...` attaches semantic flags like `NoThrow`, `Const`, `ReturnsTwice`, and `NoReturn`.
- Dependencies: relies on Clang’s builtin/TableGen framework plus target feature names understood elsewhere in Clang/LLVM. The prototypes use Clang vector spellings like `_Vector<16, unsigned char>` and scalar types like `__int128_t`.
- Integration role: this is the source-of-truth mapping from frontend builtin identifiers to SystemZ instruction-shaped operations. The dense vector sections mirror ISA chapters, so frontend type checking and later lowering depend on these exact signatures and feature tags.
- Risks:
  - Manual prototype or attribute mistakes would silently mis-model instruction semantics.
  - Prefix/no-prefix split is easy to misuse; transactional builtins intentionally bypass `__builtin_s390_`.
  - Many `...s` variants take trailing `int *` condition-code outputs; those are easy to misread or misdeclare.
- Study notes:
  - Read the file as grouped by ISA facility, not alphabetically.
  - Start with the two helper classes, then inspect feature blocks to understand which builtins are always present vs facility-gated.
  - The comments about direct instruction mapping and CC-returning variants are important for reasoning about ABI-visible behavior.
