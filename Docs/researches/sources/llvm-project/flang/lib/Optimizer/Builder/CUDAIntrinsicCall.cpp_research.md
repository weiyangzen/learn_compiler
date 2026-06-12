# Research: sources/llvm-project/flang/lib/Optimizer/Builder/CUDAIntrinsicCall.cpp

## Purpose

This file maps CUDA Fortran intrinsic names to FIR/MLIR generator routines and implements those routines using NVVM, LLVM dialect, vector, SCF, and FIR operations. It covers atomics, warp/block synchronization, CUDA stream runtime calls, cooperative group queries, cached-load helper calls, and Tensor Memory Accelerator bulk operations.

## Important APIs/Data Structures

- `cudaHandlers` is the sorted intrinsic handler table mapping names to `CUDAIntrinsicLibrary` generators and argument lowering rules.
- `findCUDAIntrinsicHandler` performs binary lookup in the sorted handler table.
- `CUDAIntrinsicLibrary` generator methods include atomic operations, barriers, CUDA stream wrappers, `__ld*` load helpers, clock/timer intrinsics, match/vote sync, sync/thread-fence operations, cooperative group records, and TMA bulk load/store/wait operations.
- Helpers include `convertPtrToNVVMSpace`, `genAtomBinOp`, `insertValueAtPos`, `setAlignment`, `genTMABulkLoad`, and `genTMABulkStore`.

## Control Flow

Intrinsic lookup uses a compile-time sorted table checked by `static_assert`, then `llvm::lower_bound` to find the matching handler. Generators assert their expected argument counts, unwrap `fir::ExtendedValue` bases when needed, convert FIR references or boxes to LLVM/NVVM pointer forms, and emit the appropriate MLIR operation sequence.

Atomic generators generally call `LLVM::AtomicRMWOp` or `LLVM::AtomicCmpXchgOp`, with special vector paths packing values into MLIR vectors or inline PTX. Barrier and synchronization generators emit NVVM barrier, mbarrier, syncwarp, vote, match, membar, and inline PTX operations. CUDA stream generators create or reference runtime function declarations using `RTNAME_STRING` names and emit `fir.call`. Cooperative group generators allocate result records and store computed size/rank fields. TMA generators compute byte sizes, cast pointers to target NVVM address spaces, set shared-memory alignment where possible, and emit NVVM async copy or inline PTX sequences.

## Dependencies

The file depends on CUDA intrinsic builder declarations, FIR builder utilities, mutable box support, CUF dialect operations, HLFIR operations, runtime entry names, MLIR index, SCF, vector, LLVM, and NVVM dialect operations. It also uses FIR box/address helpers and FIR function creation utilities.

## Integration Points

The handler table is used by intrinsic-call lowering to recognize CUDA Fortran-specific intrinsic names. The generated operations integrate with CUDA/NVVM lowering, CUDA runtime support routines, CUF shared-memory operations, and cooperative group derived types expected by CUDA Fortran semantics.

## Risks

The handler table must remain sorted or lookup breaks at compile time. Many generators assume exact argument counts and specific scalar/vector or record result types. Address-space casts must match NVVM expectations for shared, shared-cluster, and global memory. Inline PTX strings are brittle and target-specific. TMA helpers rely on correct element sizes and 16-byte alignment. Some runtime wrappers convert stream values differently; inconsistent integer widening can cause ABI mismatches.

## Test/Build Signals

Signals include CUDA Fortran intrinsic lowering tests that check generated NVVM/LLVM/FIR operations for atomics, sync, vote/match, cooperative groups, stream functions, cached loads, and TMA bulk copies. Build coverage requires NVVM, LLVM, vector, SCF, CUF, FIR, and HLFIR dialects to be linked into `FIRBuilder`.
