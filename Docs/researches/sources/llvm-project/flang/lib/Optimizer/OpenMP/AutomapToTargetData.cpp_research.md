# Research: sources/llvm-project/flang/lib/Optimizer/OpenMP/AutomapToTargetData.cpp

## Purpose
This pass adds OpenMP target enter/exit data operations for declare-target globals marked with the automap flag. It tracks allocation and deallocation patterns for those globals and inserts corresponding `omp.map.info`, `omp.target_enter_data`, and `omp.target_exit_data` operations.

## Important APIs and Data Structures
- `AutomapToTargetDataPass` derives from generated `AutomapToTargetDataPassBase`.
- `needsBoundsOps(Value)` detects pointer-like variables with dynamic size.
- `genBoundsOps` emits OpenMP map bounds using FIR/HLFIR data-operand helpers.
- `findRelatedAllocmemFreemem` traces a `fir.address_of` through `hlfir.declare` users to locate allocation stores and deallocation loads.
- The pass uses `omp::DeclareTargetInterface`, `omp::MapInfoOp`, `omp::TargetEnterDataOp`, and `omp::TargetExitDataOp`.

## Control Flow
The pass locates the surrounding module and creates a FIR builder. It collects FIR globals that are declare-target, automap-enabled, and not host-only. For each symbol use of those globals, it identifies `fir.addr_of` users and derives related allocation stores and free loads. It then inserts a map-info op after each memory operation, optionally adds bounds for dynamic-size objects, and creates either target-enter data for stores or target-exit data for loads.

## Dependencies
The pass depends on FIR builder/directive helpers, FIR and HLFIR ops, FIR kind mapping, OpenMP dialect interfaces, and MLIR pass/operation support.

## Integration Points
It supplements OpenMP declare-target handling by creating explicit data movement around allocation lifetime events. It must run after FIR/HLFIR lowering has produced the expected global declaration, embox, allocmem, load, box_addr, and freemem patterns.

## Risks
Pattern matching is narrow and assumes `fir.addr_of` has a single `hlfir.declare` use. Unrecognized allocation/deallocation shapes will not be automapped. Bounds generation assumes non-optional operands and contiguous data. Map flags are selected solely from whether the memory operation is a store (`to`) or load/free path (`del`), so unusual lifetime IR may be misclassified.

## Test and Build Signals
The pass builds in `FlangOpenMPTransforms`. Tests should cover automap globals with allocmem/embox/store and load/box_addr/freemem patterns, dynamic bounds generation, host-only declare-target exclusion, and cases with no symbol uses.
