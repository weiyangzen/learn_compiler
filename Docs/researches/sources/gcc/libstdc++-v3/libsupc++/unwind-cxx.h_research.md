# Research: sources/gcc/libstdc++-v3/libsupc++/unwind-cxx.h

## Purpose
Defines the core C++ exception object layouts and helper accessors shared by the `libsupc++` unwinding implementation and compiler-generated EH code.

## Important APIs/Data Structures
Key exported or locally significant symbols are __cxa_exception, __cxa_call_unexpected, _Unwind_Ptr, _Unwind_Exception, __cxa_refcounted_exception, __cxa_dependent_exception, __cxa_eh_globals, __cxa_call_terminate, and 9 more. Visible dependencies include <typeinfo>, <exception>, <cstddef>, "unwind.h", <bits/atomic_word.h>, <cxxabi.h>, <sys/sdt.h>, with important configuration macros such as _UNWIND_CXX_H, PROBE2, __GXX_INIT_PRIMARY_EXCEPTION_CLASS, __GXX_INIT_DEPENDENT_EXCEPTION_CLASS. Important layouts are `__cxa_exception`, `__cxa_refcounted_exception`, `__cxa_dependent_exception`, and `__cxa_eh_globals`. Inline helpers map between user object pointers, unwind headers, and those runtime records.

## Control Flow
There is little active control flow beyond inline accessors. The header mainly defines layouts and helper conversions that the throwing, catching, personality, and `exception_ptr` code all use.

## Dependencies
Direct includes are <typeinfo>, <exception>, <cstddef>, "unwind.h", <bits/atomic_word.h>, <cxxabi.h>, <sys/sdt.h>. Most exception-runtime files depend on `unwind-cxx.h` for exception header layouts and on platform unwinder interfaces such as `unwind.h`/`unwind-pe.h` through that shared contract.

## Integration Points
This header is the structural glue for `eh_throw.cc`, `eh_catch.cc`, `eh_personality.cc`, `eh_globals.cc`, `eh_ptr.cc`, ARM cleanup code, and any compiler-generated helper that needs to inspect C++ exception headers.

## Risks
Layout drift is the central risk. Offsets in these structs are assumed by multiple translation units and sometimes by compiler-generated code, so accidental padding or member-order changes would be catastrophic.

## Test/Build Signals
Because this is a structural header, signals are indirect: successful compilation of all EH runtime files plus runtime tests for throwing, catching, rethrowing, `exception_ptr`, and termination strongly imply the layouts match consumer expectations.
