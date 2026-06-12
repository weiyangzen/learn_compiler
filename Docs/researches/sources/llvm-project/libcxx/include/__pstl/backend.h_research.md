# Research: sources/llvm-project/libcxx/include/__pstl/backend.h

## Purpose
Selects and includes the configured Parallel STL backend implementation for C++17 and later. It is the aggregation point that turns backend configuration macros into concrete backend definitions.

## Important APIs/Data Structures
This file declares no new public structs. Its important surface is conditional inclusion of `__pstl/backends/default.h` plus exactly one of `serial.h`, `std_thread.h`, or `libdispatch.h`, depending on `_LIBCPP_PSTL_BACKEND_*`.

## Control Flow
At preprocessing time it includes `backend_fwd.h`, then, under `_LIBCPP_STD_VER >= 17`, chooses the matching backend include block. The default backend is always paired with the selected basis backend.

## Dependencies
Depends on `__config`, `__pstl/backend_fwd.h`, backend-selection macros, and macro push/undef/pop hygiene.

## Integration Points
Frontend PSTL algorithm headers include this to get complete dispatchable backend specializations. It coordinates with `backend_fwd.h` and `dispatch.h`.

## Risks
If no backend macro is selected, this header silently includes no concrete backend, while `backend_fwd.h` is responsible for rejecting invalid configurations. Macro mismatch can produce missing specializations later in template dispatch.

## Test/Build Signals
Build matrices should instantiate algorithms with each backend macro and with pre-C++17 modes to verify conditional inclusion and absence of accidental declarations.
