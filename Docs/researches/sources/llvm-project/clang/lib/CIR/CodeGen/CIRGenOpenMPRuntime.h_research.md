# Research: sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenOpenMPRuntime.h

Source group: `group-004865-bbd87569709b`
Grouped report: `Docs/researches/groups/group-004865-bbd87569709b_research.md`

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenOpenMPRuntime.h`
- Purpose: declares `CIRGenOpenMPRuntime`, the small runtime-policy helper owned by `CIRGenModule`.
- Important symbols:
  - `alreadyEmittedTargetDecls` tracks device-force-emitted declarations.
  - Public entrypoints are `emitTargetGlobal`, `markAsGlobalTarget`, and `emitDeclareTargetFunction`.
- Dependencies: Clang OpenMP AST decl/stmt headers, `cir::FuncOp`, LLVM `DenseSet`.
- Integration role: separates OpenMP device emission policy from generic CIR module/type lowering.
- Risks:
  - Comments indicate skip/emit polarity is easy to misread.
  - API is function/global specific and not obviously extensible to more nuanced OpenMP runtime features without expanding the state machine.
- Study notes: read together with the `.cpp`; the header alone mainly exposes the state carried between emission decisions.
