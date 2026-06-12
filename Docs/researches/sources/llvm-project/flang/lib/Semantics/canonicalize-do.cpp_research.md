# Research: sources/llvm-project/flang/lib/Semantics/canonicalize-do.cpp

## Purpose
`canonicalize-do.cpp` converts legacy labeled DO loops into explicit structured `DoConstruct` parse-tree nodes. This makes later semantic passes operate on nested loop structure instead of label-delimited statement ranges.

## Important APIs/data structures
The public API is `bool Fortran::parser::CanonicalizeDo(Program &program)`. The internal visitor `CanonicalizationOfDoLoops` post-visits `parser::Block` and uses a stack of `LabelInfo { Block::iterator iter; Label label; }` to track active labeled DO starts.

Important helpers are `CanonicalizeIfMatch` overloads and `MarkOpenMPConstruct`. The pass manipulates `Block`, `ExecutableConstruct`, `Statement<Indirection<LabelDoStmt>>`, `Statement<EndDoStmt>`, `Statement<ActionStmt>`, and `Indirection<DoConstruct>`.

## Control flow
For each block, the pass walks execution constructs in order. When it finds a `LabelDoStmt`, it pushes its label and iterator. When it sees a statement or construct whose final label matches the top of the stack, it splices the intervening block range into a new nested `DoConstruct`, converts the labeled DO into a `NonLabelDoStmt`, creates a synthetic unlabeled `EndDoStmt`, and pops matching labels.

If the matching terminator is an `END DO`, the pass replaces that terminator with a labeled `CONTINUE` action statement before splicing. For OpenMP constructs whose body final label closes a labeled DO, it marks the OpenMP directive specification with `CrossesLabelDo`.

## Dependencies
The file depends on `canonicalize-do.h`, `flang/Parser/openmp-utils.h`, parser tree walking, and parser tools. It runs in the parser namespace rather than semantics namespace because it rewrites parser structures directly.

## Integration points
OpenACC canonicalization states it runs after this pass, relying on structured `DoConstruct` nodes. OpenMP processing uses the `CrossesLabelDo` flag set here to preserve information about labeled DO interactions. Later semantic checkers see structured loops rather than label-delimited ranges.

## Risks
The transformation uses list splice and iterators heavily; incorrect iterator updates could drop or duplicate constructs. Shared terminal labels for nested labeled DO loops are handled by a loop that pops all matching labels, so regressions here can affect classic Fortran labeled DO semantics. OpenMP final-label detection must stay aligned with parser OpenMP utility APIs.

## Test/build signals
Tests should cover simple and nested labeled DO loops, multiple loops sharing one terminal label, labeled `END DO`, labeled action-statement terminators, and OpenMP/OpenACC constructs participating in labeled DO termination. Build signal is compilation into the semantics target despite the parser namespace.
