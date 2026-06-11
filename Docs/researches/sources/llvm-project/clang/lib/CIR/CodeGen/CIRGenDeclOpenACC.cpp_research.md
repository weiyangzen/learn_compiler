# Research: sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenDeclOpenACC.cpp

Source group: `group-004859-1d8baf40a45e`
Grouped report: `Docs/researches/groups/group-004859-1d8baf40a45e_research.md`

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenDeclOpenACC.cpp`
Purpose: OpenACC declaration emission for both statement-scope `declare` and global-scope `declare`/`routine` constructs.

- Important symbols: `OpenACCDeclareCleanup`, `emitOpenACCDeclare`, `emitGlobalOpenACCDecl`, `emitGlobalOpenACCDeclareDataOperands`, `OpenACCGlobalDeclareClauseEmitter`, `emitGlobalOpenACCDeclareDecl`, `emitOpenACCRoutine`, `emitGlobalOpenACCRoutineDecl`, `OpenACCRoutineClauseEmitter`, `emitOpenACCRoutineDecl`.
- Local `declare`: emits `acc.declare_enter` and pushes `OpenACCDeclareCleanup`, which synthesizes matching `acc.declare_exit` plus follow-up `copyout`/`delete` operations based on clause kind.
- Global `declare`: emits dedicated OpenACC global ctor/dtor regions per clause/variable pair, not a single combined function. Helper templates instantiate ops like `CopyinOp`, `CreateOp`, `DeclareDeviceResidentOp`, `DeclareLinkOp`.
- `routine` handling: declaration emission itself is deferred/no-op locally; module-level emission creates `acc.routine` symbols and updates the function’s `routine_info` attribute using clause visitors.
- Dependencies: MLIR OpenACC dialect ops/attrs, AST OpenACC decl/clause classes, helper conversion routines in `CIRGenOpenACCHelpers.h`.
- Integration role: this is the OpenACC-specific path that extends general CIRGen declaration emission with accelerator data-lifetime metadata and routine annotations.
- Risks: logic assumes constrained clause forms and uses `llvm_unreachable` on unexpected defining ops/data clauses; correctness depends on Sema-normalized inputs. Global declare emission duplicates similar ctor/dtor setup code.
- Study notes: the two clause visitors are the best entry points; they encode which OpenACC clauses are currently supported and how they map to MLIR ops.
