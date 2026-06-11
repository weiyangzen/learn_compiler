# Research: sources/llvm-project/llvm/lib/TableGen/TGParser.cpp

Source group: `group-006397-b082d322bdc2`
Grouped report: `Docs/researches/groups/group-006397-b082d322bdc2_research.md`

## `sources/llvm-project/llvm/lib/TableGen/TGParser.cpp`
- Purpose: implements most of the TableGen parser and its semantic actions: scope lookup, template argument binding, record/multiclass inheritance, `foreach`/`if` lowering, `let` application, value parsing, and final record materialization into `RecordKeeper`.
- Important symbols/configuration: `checkConcrete`/`checkBitsConcrete` enforce resolved initializers; `QualifyName` and `QualifiedNameOfImplicitName` manage implicit `NAME` scoping; `TGVarScope::getVar` resolves locals, fields, template args, foreach iterators, and multiclass args; `SetValue` now supports `LetMode::{Replace,Append,Prepend}` with type-specific concatenation for list/string/dag; `resolve` executes deferred `ForeachLoop`/if-lowered loops with substitution stacks; `addDefOne` finalizes defs, assertions, dumps, defsets, and uniqueness checks.
- Dependencies: tightly coupled to `TGLexer`, `Record`/`RecordVal`/`Init` subclasses, `MapResolver`, `ArgumentInit`, `RecTy`, and error/reporting utilities from LLVM TableGen core.
- Integration role: this is the front end for `.td` parsing; it builds the in-memory record graph consumed by TableGen backends and target descriptions. It also owns syntax and semantics for bang operators, class/multiclass expansion, anonymous defs, defsets, `deftype`, `defvar`, `dump`, and assertions.
- Risks: semantics are spread across parse and post-parse resolution, so behavior depends on when `Final` resolution happens; `append`/`prepend` only work for list/string/dag and reject bit-slices; many paths depend on `TypedInit` casts and can fail late; top-level `dump` forces eager reference resolution with a dummy resolver; deferred loop/if lowering can make scope and type failures non-local.
- Study notes: trace `ParseObject` -> `ParseDef`/`ParseClass`/`ParseMultiClass`/`ParseDefm`; for value syntax, `ParseSimpleValue` + `ParseValue` suffix handling is the core; for multiclass expansion, follow `ParseDefm`, `resolveArgumentsOfMultiClass`, and `resolve`; for field mutation semantics, compare `ParseBodyItem`, `ParseLetList`, `ApplyLetStack`, and `SetValue`.
