# Research: sources/llvm-project/clang/test/CIR/CodeGenOpenACC/private-clause-pointer-array-recipes-CtorDtor.cpp

Source group: `group-005087-33ad5874d035`
Grouped report: `Docs/researches/groups/group-005087-33ad5874d035_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenOpenACC/private-clause-pointer-array-recipes-CtorDtor.cpp`
Purpose: extensive regression coverage for OpenACC privatization of pointer-shaped data with non-trivial pointee type `CtorDtor`. It checks how CIR synthesizes backing storage for pointee graphs, wires pointer levels together, and emits ctor/dtor walks for bounded slices over pointers, arrays-of-pointers, and pointers-to-arrays.

Important symbols/configuration: `CtorDtor` again forces explicit ctor/dtor calls; `do_things<T>` covers `T *OnePtr`, `T **TwoPtr`, `T ***ThreePtr`, `T *ArrayOfPtr[5]`, `using TArrayTy = T[5]; TArrayTy *PtrToArrays;`, `T **ArrayOfPtrPtr[5]`, `TArrayTy **PtrPtrToArray;`, and `using PtrTArrayTy = T*[5]; PtrTArrayTy *PtrArrayPtr;`. Recipe names encode both bound depth and type shape, for example `ZTSP8CtorDtor`, `ZTSPA5_8CtorDtor`, `ZTSA5_PP8CtorDtor`.

Dependencies/integration role: this is a shape/lowering stress test for CIR OpenACC privatization. It depends on dynamic-size `cir.alloca`, bound extraction from `acc.data_bounds_ty`, pointer arithmetic with `cir.mul` and `cir.ptr_stride`, array decay/bitcast behavior, and ctor/dtor calls into `_ZN8CtorDtorC1Ev` / `_ZN8CtorDtorD1Ev`. It verifies how the compiler constructs transient pointee storage and pointer tables before element initialization.

Risks: highest brittleness in the group. The checks lock down exact staging of intermediate allocas, byte-size computations (`4`, `8`, `20`, `40`), pointer-tree assembly order, and nested loop structure. Any refactor in CIR’s representation of pointer privatization, allocation sizing, or decay/load placement will likely require broad test updates. The file also contains many similar patterns, so copy/paste mistakes in checks would be hard to spot.

Study notes: a recurring pattern is “allocate pointer container, allocate backing storage for next level, populate pointer slots, then run bounded ctor loops over ultimate `CtorDtor` elements”; full `private(ptr)` cases only allocate the top-level pointer object, while bounded `ptr[A:B]` and deeper sections synthesize dynamic backing storage; pointer-to-array and array-of-pointer cases demonstrate two different decomposition strategies depending on whether the fixed-size array is at the pointee level or the object level.
