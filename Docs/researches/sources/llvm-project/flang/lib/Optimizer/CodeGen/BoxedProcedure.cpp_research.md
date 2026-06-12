# Research: sources/llvm-project/flang/lib/Optimizer/CodeGen/BoxedProcedure.cpp

## Purpose

`BoxedProcedure.cpp` implements the boxed procedure codegen pass. It rewrites FIR `!fir.boxproc` procedure references into function-pointer forms and, when needed, materializes trampolines for internal procedures that capture a host static chain.

## Important APIs and Data Structures

- `BoxprocTypeRewriter` is an `mlir::TypeConverter` that detects and converts `fir::BoxProcType` wherever it appears, including function types, tuples, records, boxes, references, pointers, heaps, sequences, and type descriptors.
- `BoxedProcedurePass` is generated from `GEN_PASS_DEF_BOXEDPROCEDUREPASS` and runs over a module when `useThunks` is enabled.
- `trampolineHandles` records runtime trampoline handles that must be freed before returns in the current function.
- `trampolineCallableMap` caches adjusted callable addresses by emboxed function SSA value to avoid duplicate safe trampolines in one host function.
- Rewritten operations include `fir.box_addr`, `func.func`, `fir.emboxproc`, `fir.global`, `fir.alloca`, `fir.allocmem`, `fir.coordinate_of`, `fir.field_index`, `fir.len_param_index`, type attributes, result types, and region block arguments.

## Control Flow

The pass first constructs a `BoxprocTypeRewriter`. In safe-trampoline mode it processes one function at a time, clears trampoline state, rewrites operations, then inserts `TrampolineFree` calls before every `func.return`; non-function module-level operations are processed separately. In legacy mode it walks all module operations directly.

For `fir.emboxproc` without a host link, the pass replaces the box with a conversion of the function address. With a host link, legacy mode emits LLVM init/adjust trampoline intrinsics using a stack buffer sized from the target triple. Safe mode hoists runtime `TrampolineInit` and `TrampolineAdjust` into the function entry block so the handle dominates all inserted frees. It may clone a function-address defining op into the entry block, but it requires the host link to already be defined in the entry block. The original `fir.emboxproc` is replaced by a conversion of the adjusted callable address.

Type conversion mutates compatible operations in place or replaces allocation/addressing operations with converted types. Record type conversion creates suffixed FIR record types and caches conversions to handle recursive derived types.

## Dependencies

The file depends on codegen pass declarations, FIR builder and low-level intrinsic helpers, runtime trampoline wrappers, FIR dialect/type/operation definitions, FIR context target-triple support, fatal/internal-name support, MLIR pattern/pass/conversion APIs, and LLVM dense map/vector containers.

## Integration Points

This pass is part of the `FIRCodeGen` library and is registered through generated codegen pass infrastructure. It connects FIR procedure-pointer semantics to lower-level LLVM-compatible function pointers. Safe trampoline mode integrates with `Builder/Runtime/Trampoline.cpp`; legacy mode integrates with low-level LLVM trampoline intrinsics.

## Risks

Safe trampoline hoisting is sensitive to dominance: handles must be available at every return, and callable addresses must dominate uses. The code rejects host links defined outside the entry block because cloning only the host defining op would miss initialization stores. Cleanup insertion currently targets `func.return`; new exit terminators would need review. Recursive record conversion caching must avoid both infinite recursion and stale negative conversion answers. Rewriting many operation types in place risks leaving type attributes, block arguments, or nested regions inconsistent if a new boxproc-bearing operation is not covered.

## Test and Build Signals

Build signals include successful generation of `CGPasses.h.inc`, compilation into `FIRCodeGen`, and availability of runtime trampoline declarations when safe trampolines are enabled. Test signals include FIR-to-codegen checks for procedure pointer arguments/results, boxed procedures in records/tuples/boxes, internal procedures capturing host variables, safe trampoline init/adjust/free placement on multiple returns, duplicate emboxing cache behavior, legacy target-specific trampoline buffer sizing, and diagnostics for unsafe host-link hoisting.
