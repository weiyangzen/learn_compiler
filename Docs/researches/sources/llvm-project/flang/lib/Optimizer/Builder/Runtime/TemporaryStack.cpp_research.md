# Research: sources/llvm-project/flang/lib/Optimizer/Builder/Runtime/TemporaryStack.cpp

## Purpose

`TemporaryStack.cpp` emits runtime calls for temporary stacks used by HLFIR lowering to save and replay values or descriptors when compile-time storage is not sufficient.

## Important APIs and Data Structures

- Value-stack APIs: `genCreateValueStack`, `genPushValue`, `genValueAt`, and `genDestroyValueStack`.
- Descriptor-stack APIs: `genCreateDescriptorStack`, `genPushDescriptor`, `genDescriptorAt`, and `genDestroyDescriptorStack`.
- Runtime stack handles are opaque pointer-like `mlir::Value`s. Values/descriptors are passed as FIR boxes or descriptor boxes, with return boxes supplied by the caller for indexed retrieval.

## Control Flow

Create functions resolve the runtime create symbol, attach source filename and line arguments, emit the call, and return the opaque stack handle. Push functions pass the stack handle and boxed value/descriptor to the runtime. Indexed retrieval functions pass the handle, index, and caller-provided result box. Destroy functions pass the handle to the matching runtime destroy routine.

## Dependencies

The file depends on `TemporaryStack.h`, `FIRBuilder.h`, `RTBuilder.h`, and runtime declarations from `flang/Runtime/temporary-stack.h`.

## Integration Points

`Builder/TemporaryStorage.cpp` uses these wrappers for `AnyValueStack`, `AnyVariableStack`, vector-subscript shape fallback storage, and address stacks. They bridge HLFIR temporary-storage abstractions to runtime-managed storage for polymorphic, nontrivial, descriptor, and loop-spanning values.

## Risks

Correct destroy emission is required to avoid leaking runtime stacks. Caller-provided result boxes must match the stored value or descriptor shape/type. Indexing convention differs from some inline stacks: this runtime wrapper accepts the index as supplied by higher-level storage code, so counter initialization must match runtime expectations.

## Test and Build Signals

Build signals include runtime symbol lookup for value and descriptor stack APIs. Test signals include HLFIR lowering tests that store/retrieve scalars, arrays, polymorphic values, descriptors, and loop-carried temporaries, plus memory-checking tests that verify destroy calls run on all generated paths.
