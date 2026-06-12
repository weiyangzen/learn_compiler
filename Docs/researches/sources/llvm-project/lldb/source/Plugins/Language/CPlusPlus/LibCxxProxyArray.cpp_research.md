# Research: sources/llvm-project/lldb/source/Plugins/Language/CPlusPlus/LibCxxProxyArray.cpp

## Purpose
Implements synthetic children for libc++ valarray proxy arrays such as gslice_array, mask_array, and indirect_array.

## Important APIs/data structures
Defines LibcxxStdProxyArraySyntheticFrontEnd and LibcxxStdProxyArraySyntheticFrontEndCreator. Key state includes __vp_ base pointer, __1d_.__begin_/__end_ offset array, element type/size, and size_t offset element type/size.

## Control flow
Update resolves template element type, reads the __1d_ offset vector and __vp_ base pointer, and caches start/end pointers. CalculateNumChildren computes the number of offsets. GetChildAtIndex reads the offset at idx, maps it to base + offset * element_size, and returns a child named with both proxy index and target index.

## Dependencies
Depends on LibCxx.h, FormattersHelpers, ValueObject, LLVM ErrorExtras, and optional byte-size extraction.

## Integration points
Registered by libc++ valarray formatter support so proxy arrays behave like indexed views over the underlying valarray storage.

## Risks
The code assumes the proxy offset array is contiguous, nonzero offsets are valid, and __vp_/__1d_ member names match libc++. Offset zero currently returns no child, which may hide a valid first element if such a proxy encodes zero.

## Test/build signals
No local tests. Validate gslice_array, mask_array, and indirect_array displays, including empty proxies, offset-zero behavior, and element types with nontrivial size.
