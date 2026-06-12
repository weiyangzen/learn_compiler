# Research: sources/gcc/libvtv/vtv_rts.h

## Purpose
This header declares the public runtime entry points that GCC's VTV instrumentation expects to call. The comment explicitly notes that these declarations must stay synchronized with the compiler-generated declarations in `vtable-class-hierarchy.c`.

## Important APIs/Data Structures
- Registration APIs: `__VLTRegisterSet`, `__VLTRegisterSetDebug`, `__VLTRegisterPair`, `__VLTRegisterPairDebug`.
- Verification APIs: `__VLTVerifyVtablePointer` and `__VLTVerifyVtablePointerDebug`.

## Control Flow
There is no executable control flow in the header; it is a strict ABI contract between compiler-generated code and the runtime implementation.

## Dependencies
It depends on `<cstdlib>` for `size_t` and on the compiler side maintaining matching prototypes.

## Integration Points
This header is included by direct-runtime tests like `register_set_pair*.cc` and by the runtime implementation itself.

## Risks
- Prototype drift here would be catastrophic because callsites are emitted by the compiler, not handwritten at each use.

## Test/Build Signals
The file has no standalone driver. Its practical signal is successful compilation and linkage as a helper translation unit or header in the companion testcase.
