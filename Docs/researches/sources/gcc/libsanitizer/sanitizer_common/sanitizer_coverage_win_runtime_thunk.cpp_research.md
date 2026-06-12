# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_coverage_win_runtime_thunk.cpp

## Purpose
This Windows-specific file builds the SanitizerCoverage runtime thunk used by application modules when the real coverage runtime lives in a DLL. It imports the weak callback surface and makes sure the linker keeps the object file around.

## Important APIs/Data Structures
The key mechanisms are `REGISTER_WEAK_FUNCTION(Name)` expansion over `sanitizer_coverage_interface.inc` and the exported `ForceWholeArchiveIncludeForSanCov()` symbol.

## Control Flow
There is almost no runtime control flow. Under dynamic or static runtime thunk builds, the file includes the coverage interface list with macros set so every weak interface symbol is registered as an imported weak function. The extra `ForceWholeArchiveIncludeForSanCov` symbol exists purely to force linker inclusion of the object.

## Dependencies
It depends on `SANITIZER_DYNAMIC_RUNTIME_THUNK` or `SANITIZER_STATIC_RUNTIME_THUNK`, plus `sanitizer_win_defs.h`, `sanitizer_win_thunk_interception.h`, and the coverage interface symbol list.

## Integration Points
Windows application modules or DLLs link this thunk so compiler-instrumented coverage callbacks resolve into the sanitizer runtime even when the implementation is not linked directly into the image.

## Risks
If the object file is discarded, the `.drective` section will never be read and weak callback imports may not be wired correctly. The thunk also depends on the coverage interface list staying in sync with the runtime DLL's exports.

## Test/Build Signals
The file is almost entirely build-configuration driven. Successful expansion of the weak-import registrations and retention of `ForceWholeArchiveIncludeForSanCov` by the linker are the important signals.
