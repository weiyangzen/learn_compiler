# Research: sources/llvm-project/flang-rt/lib/runtime/derived-api.cpp

## Purpose
Provides C ABI entry points for derived-type lifecycle and type inquiry operations, wrapping lower-level C++ runtime implementations.

## Important APIs/data structures
Exports `RTDEF(Initialize)`, `RTDEF(InitializeClone)`, `RTDEF(Destroy)`, `RTDEF(Finalize)`, `RTDEF(ClassIs)`, `RTDEF(SameTypeAs)`, `RTDEF(ExtendsTypeOf)`, and `RTDEF(DestroyWithoutFinalization)`. Uses `Descriptor`, `DescriptorAddendum`, and `typeInfo::DerivedType`.

## Control flow
Lifecycle entry points inspect the descriptor addendum for dynamic derived-type metadata, skip work when no initialization/finalization/destruction is needed, construct a `Terminator` where source location is available, and call `Initialize`, `InitializeClone`, `Finalize`, or `Destroy`. Type inquiry helpers compare intrinsic type codes, derived-type pointers, uninstantiated type metadata, and parent chains.

## Dependencies
Includes public `flang/Runtime/derived-api.h`, internal `derived.h`, descriptor utilities, terminator/tools, and type-info metadata.

## Integration points
Called directly by compiler-generated runtime calls for derived-type initialization, finalization, destruction, clone allocation, `CLASS IS`, `SAME_TYPE_AS`, and `EXTENDS_TYPE_OF`. It is the ABI boundary above `derived.cpp`.

## Risks
Null or missing addenda must be treated conservatively. Unlimited polymorphic and unallocated/disassociated cases have standard-specific behavior in `ExtendsTypeOf`. `Destroy` lacks source file/line information and uses a null terminator path downstream.

## Test/build signals
Tests should cover intrinsic vs derived type inquiries, parent extension chains, uninstantiated parameterized types, unallocated polymorphic mold cases, and lifecycle no-op flags. No local build or test was run for this research note.
