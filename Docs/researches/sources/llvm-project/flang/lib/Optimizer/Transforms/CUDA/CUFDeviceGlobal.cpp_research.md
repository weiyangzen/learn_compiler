# Research: sources/llvm-project/flang/lib/Optimizer/Transforms/CUDA/CUFDeviceGlobal.cpp

## Purpose
`CUFDeviceGlobal.cpp` identifies FIR globals needed by CUDA device code and clones them into the GPU module. It also handles unified-memory host globals by creating external GPU-module declarations.

## Important APIs/Data Structures
The pass is `CUFDeviceGlobal`. Helper functions include `processAddrOfOp`, `processTypeDescriptor`, `processAllocaOp`, `processEmboxOp`, `prepareImplicitDeviceGlobals`, and `processPotentialTypeDescriptor`. Candidate globals are stored in a `DenseSet<fir::GlobalOp>`.

## Control Flow
The pass scans CUDA-attributed functions and `cuf.kernel` regions for `fir.address_of`, record type descriptors, embox, and alloca uses. It creates or gets the GPU module, adds explicitly registered device globals, adds dense constant sequence globals, adds type descriptors for relevant record types, then clones all candidates into the GPU symbol table. Under CUDA unified memory, plain nonconstant globals without CUF data attributes are cloned with body, initializer, and link name removed so PTX emits extern globals.

## Dependencies
The file depends on CUF common helpers, CUF/FIR/HLFIR dialects, internal name utilities, CUDA runtime constants, Fortran allocatable support, symbol tables, NVVM dialect, and dialect conversion infrastructure.

## Integration Points
The cloned globals are consumed by device function lowering, shared registration in `CUFAddConstructor`, and later GPU/NVVM lowering. The external unified-memory declarations pair with constructor-time `CUFRegisterExternalVariable` calls.

## Risks
Skipping dead declares is configurable because debug-preserving pipelines may later copy otherwise dead references into kernels. Candidate discovery is syntactic and may miss globals referenced through less direct mechanisms. Unified-memory extern behavior relies on default external linkage after `linkName` removal. Recursive global scanning for type descriptors can expand the candidate set substantially.

## Test/Build Signals
Tests should cover explicit device/constant/managed globals, implicit globals referenced from device functions and kernels, dead declare skipping on and off, record type descriptors, dense constant arrays, duplicate avoidance in the GPU symbol table, and unified-memory external declaration rewriting. Build signals require CUF and FIR dialect support plus GPU/NVVM integration.
