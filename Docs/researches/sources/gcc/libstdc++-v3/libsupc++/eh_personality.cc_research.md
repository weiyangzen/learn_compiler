# Research: sources/gcc/libstdc++-v3/libsupc++/eh_personality.cc

## Purpose
Implements the GNU C++ personality routine that the unwinder calls in phase 1 and phase 2 to parse LSDA tables, choose handlers, enforce exception specifications, and install landing pads.

## Important APIs/Data Structures
Key exported or locally significant symbols are _Unwind_Ptr, _Unwind_Context, _Unwind_GetRegionStart, _Unwind_Control_Block, __cxa_type_match, _Unwind_decode_typeinfo_ptr, _Unwind_Word, _Unwind_Exception, and 19 more. Visible dependencies include <bits/c++config.h>, <cstdlib>, <bits/exception_defines.h>, <cxxabi.h>, "unwind-cxx.h", "unwind-pe.h", with important configuration macros such as get_adjusted_ptr, CONTINUE_UNWINDING, PERSONALITY_FUNCTION, __builtin_eh_return_data_regno. The core working structure is `lsda_header_info`, which caches parsed LSDA header fields such as `LPStart`, type-table base, action table, and encoding values. Several helpers then decode type entries and saved barrier-cache state.

## Control Flow
Phase 1 parses the LSDA, scans call-site and action records, and caches candidate handler state. Phase 2 installs registers for the landing pad or continues unwinding. Helper branches cover ARM versus generic unwinders, cleanups versus catches, foreign exceptions, and exception-specification or `noexcept` failures.

## Dependencies
Direct includes are <bits/c++config.h>, <cstdlib>, <bits/exception_defines.h>, <cxxabi.h>, "unwind-cxx.h", "unwind-pe.h". Most exception-runtime files depend on `unwind-cxx.h` for exception header layouts and on platform unwinder interfaces such as `unwind.h`/`unwind-pe.h` through that shared contract.

## Integration Points
This file integrates into GCC's exception pipeline: compiler-generated landing-pad metadata, unwinder callbacks, the shared layouts in `unwind-cxx.h`, and user-facing `<exception>` or `<typeinfo>` behavior all depend on it.

## Risks
This is one of the highest-risk files in the directory. It must parse target-specific LSDA encodings exactly, cooperate with the unwinder in both phases, and preserve cached metadata for later helpers; any mistake typically produces crashes or misrouted exception handlers rather than clean failures.

## Test/Build Signals
Strong validation requires compiler-generated try/catch, cleanup, `throw;`, unexpected/noexcept failure, foreign exception, and exception-specification scenarios across supported unwinders.
