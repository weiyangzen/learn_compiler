# Research: sources/llvm-project/flang/include/flang/Optimizer/OpenMP/Utils.h

## Purpose
`OpenMP/Utils.h` defines small shared OpenMP utility types used by Flang OpenMP passes.

## Important APIs/data structures
The only declared data structure is `flangomp::DoConcurrentMappingKind`, with values `DCMK_None`, `DCMK_Host`, and `DCMK_Device`.

## Control flow
There is no algorithmic control flow. The enum is used by pass options and pipeline configuration to decide whether `DO CONCURRENT` loops should remain unchanged, lower to host OpenMP parallelism, or lower for GPU/device execution.

## Dependencies
The file has no external includes, keeping it suitable for generated pass option types.

## Integration points
`OpenMP/Passes.td` references the enum in the `omp-do-concurrent-conversion` option. `OpenMP/Passes.h` includes this header so generated declarations can name the enum.

## Risks
Changing enumerator names or namespace breaks generated pass option code and command-line value mappings. Adding modes requires updating `Passes.td` command-line choices and pass implementation logic.

## Test/build signals
Build coverage comes from generated OpenMP pass declarations. Pass option parsing tests for `map-to=none`, `map-to=host`, and `map-to=device` cover the public contract.
