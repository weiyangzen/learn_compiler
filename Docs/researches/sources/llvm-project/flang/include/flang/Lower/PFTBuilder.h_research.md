# Research: sources/llvm-project/flang/include/flang/Lower/PFTBuilder.h

## Purpose
`PFTBuilder.h` defines the Pre-FIR Tree interface: a structured, lowering-oriented view over the Fortran parse tree that preserves parse-node references, semantic scopes, control-flow links, variables, and contained program units.

## Important APIs/Data Structures
- `ReferenceVariantBase` stores const or mutable references in variant form and supports typed access/visitation.
- `Evaluation` represents executable statements, constructs, directives, labels, nested evaluation lists, successors, block links, and structured/unstructured flags.
- `Variable` models nominal variables and aggregate stores for EQUIVALENCE/COMMON-style aliasing.
- `FunctionLikeUnit`, `ModuleLikeUnit`, `BlockDataUnit`, directive units, and `Program` organize top-level PFT structure.
- `createPFT` builds the PFT from parser program, semantics context, and lowering options.
- Variable-list helpers collect ordered variables/equivalence stores by scope or dependency.

## Control Flow
PFT construction classifies parse nodes into action statements, construct statements, constructs, directives, end statements, and program units. Evaluations form lexical and control-successor links and may contain nested evaluations for structured constructs. Function-like units track labels, assigned-goto label maps, contained units, entry points, host associations, IEEE mode flags, and final blocks. Helper traversal can find ancestors and visit all referenced symbols.

## Dependencies
The header depends on parser parse-tree types, semantics scopes/symbols/common blocks/preserved USE statements, host associations, PFT definitions, LLVM raw streams/error handling, and common reference/template utilities.

## Integration Points
The lowering bridge consumes PFT instead of raw parse trees for FIR generation. Directive utilities inspect PFT evaluations and blocks. Host association lowering is stored on function-like units. Variable collection feeds symbol allocation, equivalence aggregate creation, and module/global instantiation.

## Risks
Because PFT stores references into the parse tree, the parse tree must remain stable for the PFT lifetime. Control-flow links must correctly distinguish structured and unstructured constructs. Variable alias/aggregate metadata is subtle and can affect storage layout and initialization.

## Test/Build Signals
Tests should include PFT dumps for programs, modules, internal procedures, alternate ENTRY, labels/gotos, IF/DO/WHERE/FORALL constructs, directives, EQUIVALENCE/COMMON, and host association cases. Build failures often reflect parser tuple membership or semantic type changes.
