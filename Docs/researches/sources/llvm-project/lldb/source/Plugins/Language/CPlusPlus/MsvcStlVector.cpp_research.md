# Research: sources/llvm-project/lldb/source/Plugins/Language/CPlusPlus/MsvcStlVector.cpp

## Purpose
This file implements synthetic children for MSVC STL `std::vector<T>` and the specialized `std::vector<bool>`. It maps vector storage pointers or packed bits in target memory to indexed LLDB children.

## Important APIs/data structures
The exported creator is `MsvcStlVectorSyntheticFrontEndCreator`. `MsvcStlVectorSyntheticFrontEnd` handles normal vectors using `_Mypair._Myval2._Myfirst` and `_Mylast`. `MsvcStlVectorBoolSyntheticFrontEnd` handles packed `vector<bool>` using `_Mysize`, `_Myvec._Mypair._Myval2._Myfirst`, element bit size, base data address, and a cache of created boolean child values.

## Control flow
For normal vectors, `Update` locates start/end pointers and derives the pointee type and byte size. `CalculateNumChildren` validates null/default states, pointer ordering, and byte-size divisibility, then returns `(finish - start) / element_size`. `GetChildAtIndex` creates a child from `start + idx * element_size`. For `vector<bool>`, `Update` reads the logical count and packed backing pointer, determines the backing element bit size, and records execution context. `GetChildAtIndex` reads the backing integer containing the requested bit, extracts the bit, builds a bool data buffer, and returns an indexed child.

## Dependencies
The code depends on `MsvcStl.h`, `FormattersHelpers`, `TypeSynthetic`, `ValueObject`, `Process::ReadScalarIntegerFromMemory`, `DataBufferHeap`, `DataExtractor`, and LLVM error logging. It assumes current MSVC vector field names and packed `vector<bool>` storage as integer words.

## Integration points
The creator distinguishes normal `vector<T>` by `_Mypair` and `vector<bool>` by `_Myvec`, avoiding template-parameter inspection because PDB may omit it. Synthetic children use LLDB indexed naming and support `GetIndexOfChildWithName` for expression-style child lookup.

## Risks
Incorrect or missing element byte size can make child count invalid. Corrupt pointers are detected through null, ordering, and divisibility checks, but child creation still relies on valid target memory. `vector<bool>` assumes backing word bit size and bit numbering from `Scalar::GetAPSInt`; platform or STL layout changes could break it. The normal vector path does not bounds-check in `GetChildAtIndex` beyond caller behavior.

## Test/build signals
Tests should cover empty/default vectors, normal vectors of primitive and struct elements, invalid pointer states, `GetIndexOfChildWithName`, packed `vector<bool>` across word boundaries, and PDB cases. Build signal is successful compilation with LLDB data formatter dependencies; runtime signal is correct child counts and values.
