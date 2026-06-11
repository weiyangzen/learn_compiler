# Research: sources/llvm-project/clang/include/clang/Basic/arm_neon_incl.td

Source group: `group-004795-159e7ede6c3a`
Grouped report: `Docs/researches/groups/group-004795-159e7ede6c3a_research.md`

## `sources/llvm-project/clang/include/clang/Basic/arm_neon_incl.td`
- Purpose: shared NEON TableGen infrastructure used by `arm_neon.td` and `arm_fp16.td`.
- Important symbols/configuration:
  - Operation DSL: `Operation`, `Op`, `LOp`, and DAG operators such as `op`, `call`, `call_mangled`, `cast`, `bitcast`, `dup`, `dup_typed`, `save_temp`, `name_replace`, `literal`, `shuffle`.
  - Shuffle/set-theory machinery: `mask0`, `mask1`, `interleave`, `decimate`, `rotl/rotr`, `highhalf/lowhalf`, `rev`.
  - Instruction base class `Inst` carries `Name`, `Prototype`, `Types`, guards, operation expansion, endianness/test flags, and immediate checks.
  - Instruction subclasses separate builtin-backed declarations (`SInst`, `IInst`, `WInst`, `VInst`) from operator-expanded/testing-only ones (`SOpInst`, `IOpInst`, `WOpInst`, `LOpInst`, `NoTestOpInst`).
- Dependencies: includes `arm_immcheck_incl.td`, so immediate validation policy is factored outside this file.
- Integration role: this is the schema for NEON intrinsic generation. `arm_neon.td` mainly instantiates these classes; the backend must understand the prototype/type mini-language and the operation DAG vocabulary defined here.
- Risks:
  - The prototype/typespec encoding is terse and overloaded; misunderstanding modifier semantics (`Q`, `H`, `!`, `I`, `P`, `V`, etc.) will propagate to every consumer file.
  - `Operation` DAGs can call other intrinsics by raw or mangled name, creating hidden coupling between definitions.
  - Test-generation flags such as `InstName`, `isHiddenWInst`, and `isHiddenLInst` are easy to overlook but affect emitted tests and instruction naming.
- Study notes: learn the type/prototype grammar here before reading `arm_neon.td`. The highest-value items are the `Inst` fields, the distinction between builtin-backed and operator-backed instruction classes, and the documented meaning of typespec/prototype modifiers.
