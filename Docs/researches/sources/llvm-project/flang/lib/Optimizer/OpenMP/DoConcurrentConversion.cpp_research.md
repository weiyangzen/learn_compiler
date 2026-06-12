# Research: sources/llvm-project/flang/lib/Optimizer/OpenMP/DoConcurrentConversion.cpp

## Purpose
This pass converts FIR `do concurrent` constructs into OpenMP loop constructs, either for host execution or target-device execution. Device mapping creates an OpenMP target/teams/parallel/distribute/wsloop/loop_nest structure with map info for loop live-ins; host mapping creates parallel/wsloop/loop_nest structure.

## Important APIs and Data Structures
- `DoConcurrentConversion` is an `OpConversionPattern<fir::DoConcurrentOp>`.
- `DoConcurrentConversionPass` owns pass options and full conversion setup.
- `looputils::InductionVariableInfo` captures iteration-variable allocation and update operations.
- `collectLoopLiveIns`, `collectLoopLocalValues`, and `localizeLoopLocalValue` classify values used by the loop.
- `TargetDeclareShapeCreationInfo` records FIR shape/shape_shift data needed to rebuild HLFIR declares inside target regions.
- Helpers generate OpenMP target, teams, parallel, distribute, wsloop, loop_nest, private clauses, reduction clauses, map-info ops, and converted reduction/private declarations.

## Control Flow
The conversion pattern finds the terminal `fir.do_concurrent.loop`, collects induction-variable info, live-ins, loop-local allocas, and locals/reductions. In device mode it builds loop-nest bounds with host-eval captures, creates map-info operations for live-ins, emits an `omp.target` with block arguments and rebuilt HLFIR declares, then creates `omp.teams`. It always creates an `omp.parallel`, optionally a composite `omp.distribute`, and then an `omp.wsloop` containing an `omp.loop_nest` cloned from the FIR loop body.

After cloning, it remaps local and reduction region arguments from FIR loop-nest arguments to the OpenMP parallel/wsloop arguments, removes extra loop-nest arguments, moves allocation/setup operations out of the erased `fir.do_concurrent`, marks nested unordered loops to skip conversion, and erases the original op. The pass uses MLIR dialect conversion with dynamic legality so skipped nested loops can remain.

## Dependencies
The file depends on FIR builder/directive utilities, HLFIR tools and ops, OpenMP pass declarations and utility helpers, OpenMP support utilities, MLIR slice/region utilities, OpenMP dialect conversion, and LLVM OpenMP constants.

## Integration Points
This pass turns FIR concurrency into OpenMP IR consumed by later OpenMP lowering, loop conversion, target outlining, and device code-generation passes. It also generates OpenMP declare-reduction/private-clause operations from FIR localizer and reducer symbols and may request implicit default mappers for derived types with allocatable fields.

## Risks
Several paths are intentionally TODO-limited: unsupported shape producers, `local_init`, mapped variables defined by `fir.box_addr`, and nested record types. Induction-variable discovery depends on the current Flang loop-body shape. Device mapping must keep host-evaluated bounds, map block arguments, shape temporaries, and HLFIR declarations consistent; mistakes cause dominance or verifier failures. Loop-local value movement assumes the alloca is exclusively used inside the loop.

## Test and Build Signals
The pass builds in `FlangOpenMPTransforms`. Tests should cover host and device mappings, collapsed loop bounds, scalar and array live-ins, reductions, local variables, shape and shape_shift rematerialization, derived type mapping, nested unordered loops skipped from conversion, invalid `map-to` options, and verifier-clean OpenMP IR after conversion.
