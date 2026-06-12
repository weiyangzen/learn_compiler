# Research: sources/llvm-project/flang/lib/Optimizer/Transforms/AddDebugInfo.cpp

## Purpose
`AddDebugInfo.cpp` implements the `fir::createAddDebugInfoPass` module pass. It decorates FIR/MLIR modules, functions, globals, common blocks, local declarations, module imports, and OpenMP target regions with LLVM dialect debug metadata so later LLVM IR lowering can emit DWARF information for Flang.

## Important APIs/Data Structures
The central type is `AddDebugInfoPass`, derived from `fir::impl::AddDebugInfoBase`. It caches `DIModuleAttr` values in `moduleMap`, per-function `DICommonBlockAttr` values in `commonBlockMap`, pending common-block global expressions in `globalToGlobalExprsMap`, and `fir.module_debug_imports` operations in `moduleDebugImportsByName`. Key helpers include `DebugTypeGenerator::convertType`, `debugInfoIsAlreadySet`, `getTargetFunctionName`, `lookupDIGlobalVariable`, `getOrCreateModuleAttr`, `getOrCreateCommonBlockAttr`, and handlers for `fir::cg::XDeclareOp`, `fir::DeclareValueOp`, `fir::GlobalOp`, `mlir::func::FuncOp`, and `fir::UseStmtOp`.

## Control Flow
`runOnOperation` builds a `SymbolTable`, reads or creates the module data layout, optionally emits a `llvm.module_flags` DWARF-version flag, computes `DIFileAttr` and `DICompileUnitAttr`, and initializes `DebugTypeGenerator`. For full debug info, it first processes module globals reachable through declarations so `USE` imports can refer to existing `DIGlobalVariableAttr`s. It then walks all functions through `handleFuncOp`, which builds `DISubprogramAttr`, handles internal procedures and module scopes, optionally emits target-region subprograms, expands `USE` statements into imported entities, finds the current dummy scope, and annotates declaration operations as locals or globals. After functions, the pass attaches collected common-block expressions to their storage globals and processes remaining globals.

## Dependencies
This file depends on FIR, FIRCG, FIR type/support utilities, `DebugTypeGenerator`, `NameUniquer`, Flang version support, MLIR func/DLTI/LLVM/OpenMP location metadata APIs, data-layout support, and LLVM DWARF/path/file utilities. It assumes FIR symbol names can be demangled with `fir::NameUniquer` and that the module has or can receive a valid MLIR data layout.

## Integration Points
The pass is exposed by `fir::createAddDebugInfoPass(fir::AddDebugInfoOptions)` and generated pass definitions from `Passes.h.inc`. It feeds LLVM dialect translation by placing LLVM debug attributes in fused locations and by creating module flags/global ctor metadata operations. It also coordinates with OpenMP target lowering by pre-creating target-region `DISubprogramAttr`s, and with module `USE` lowering via `fir::UseStmtOp` and `fir::ModuleDebugImportsOp`.

## Risks
The pass has a large semantic surface: wrong name demangling, stale symbol-table entries, or missing declaration locations can produce misleading debug info. Common block naming includes a FIXME hack that strips a trailing underscore. Module line numbers are guessed from the first member. `getTargetFunctionName` asserts that target operations have file locations. `emitFakeUseForArguments` changes IR by adding `fir.fake_use` near returns. The pass signals failure on missing data layout, but many individual metadata gaps are handled conservatively rather than failing.

## Test/Build Signals
Build coverage comes through `FIRTransforms` in `CMakeLists.txt` and dependencies on `FIROptTransformsPassIncGen`, FIR dialects, LLVM dialect, OpenMP dialect, and `FIRCodeGen`. Useful tests should check full versus line-table-only debug levels, internal procedures, program entry naming, module variables, common blocks with offsets, `USE` with ONLY/renames/transitive imports, OpenMP target regions, split DWARF fields, and data-layout-missing diagnostics.
