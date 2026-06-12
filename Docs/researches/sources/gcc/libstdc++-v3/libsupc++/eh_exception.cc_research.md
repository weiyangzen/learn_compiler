# Research: sources/gcc/libstdc++-v3/libsupc++/eh_exception.cc

## Purpose
Provides core `std::exception` and `std::bad_exception` implementations plus the concrete `__forced_unwind` and `__foreign_exception` destructors used by the exception runtime.

## Important APIs/Data Structures
Key exported or locally significant symbols are exception::~exception, __forced_unwind::~__forced_unwind, __foreign_exception::~__foreign_exception, _ZGTtNKSt9exceptionD1Ev, _ZGTtNKSt9exception4whatEv, _ZGTtNKSt13bad_exceptionD1Ev, _ZGTtNKSt13bad_exception4whatEv. Visible dependencies include "typeinfo", "exception", <cxxabi.h>.

## Control Flow
The file mainly provides out-of-line vtable anchors and simple `what()` accessors. The transactional clone symbols forward to the non-transactional member implementations rather than duplicating logic.

## Dependencies
Direct includes are "typeinfo", "exception", <cxxabi.h>. Most exception-runtime files depend on `unwind-cxx.h` for exception header layouts and on platform unwinder interfaces such as `unwind.h`/`unwind-pe.h` through that shared contract.

## Integration Points
This file integrates into GCC's exception pipeline: compiler-generated landing-pad metadata, unwinder callbacks, the shared layouts in `unwind-cxx.h`, and user-facing `<exception>` or `<typeinfo>` behavior all depend on it.

## Risks
This file participates in exception propagation, so control-flow bugs usually become process termination, leaks, or corrupted unwinder state rather than isolated functional errors.

## Test/Build Signals
Successful `libsupc++` build is only the baseline. Real confidence comes from throw/catch/rethrow stress tests, ABI conformance tests, and target-specific unwinder coverage.
