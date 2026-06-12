# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/llvm-prettyprinters/gdb/llvm-support.cpp

## Purpose
LLVM pretty-printer regression fixture for debugger display of LLVM/MLIR data structures.

## Important APIs/Data Structures
- C/C++ functions detected: main.
- C/C++ types detected: alignas, A, B, IlistNode.
- included headers: llvm/ADT/ArrayRef.h, llvm/ADT/DenseMap.h, llvm/ADT/PointerIntPair.h, llvm/ADT/PointerUnion.h, llvm/ADT/SmallString.h, llvm/ADT/SmallVector.h, llvm/ADT/StringMap.h, llvm/ADT/Twine.h, llvm/ADT/ilist.h, llvm/Support/Error.h.
- configuration keys touched: result.

## Control Flow
- Runtime control starts in the detected function bodies, usually main or a small helper called by main, to create a predictable debug trace.

## Dependencies
- includes llvm/ADT/ArrayRef.h
- includes llvm/ADT/DenseMap.h
- includes llvm/ADT/PointerIntPair.h
- includes llvm/ADT/PointerUnion.h
- includes llvm/ADT/SmallString.h
- includes llvm/ADT/SmallVector.h
- includes llvm/ADT/StringMap.h
- includes llvm/ADT/Twine.h
- includes llvm/ADT/ilist.h
- includes llvm/Support/Error.h

## Integration Points
- Integrated with debugger pretty-printer tests and CMake/lit configuration for LLVM support display.

## Risks
- Pretty-printer expectations can become stale when LLVM/MLIR container internals change.

## Test/Build Signals
- No explicit RUN line in this file; it is validated through parent lit configuration or a companion harness.
