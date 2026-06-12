# Research: sources/gcc/libsanitizer/asan/asan_new_delete.cpp

## Purpose
Overrides or intercepts C++ `operator new`/`operator delete` families so C++ allocation flows through ASan’s allocator and carries correct stack-trace metadata, alignment handling, and out-of-memory reporting.

## Important APIs/data structures
- Macro families `OPERATOR_NEW_BODY*` and `OPERATOR_DELETE_BODY*`.
- Fake `std::nothrow_t` and `std::align_val_t` declarations to avoid `<new>`.
- Global operators for normal, array, nothrow, sized, and aligned new/delete.
- Apple-specific mangled-name interceptors (`_Znwm`, `_Znam`, `_ZdlPv`, `_ZdaPv`, etc.).

## Control flow
Each allocation operator captures a malloc stack trace and delegates to the appropriate ASan allocator helper such as `asan_new`, `asan_new_array`, `asan_new_aligned`, or their nothrow forms. Throwing variants call `ReportOutOfMemory` if allocation returns null. Each delete variant captures a free stack trace and delegates to the matching ASan deallocation routine, preserving information about array-vs-scalar, sized delete, and alignment. On Apple, the file uses symbol interception of mangled C++ names rather than plain global operator definitions so the runtime dylib can reliably override libstdc++’s operators.

## Dependencies
- ASan allocator, internal state, reporting, stack tracing, and interception helpers.
- Windows-specific export pragmas when building with MSVC dynamic CRT.

## Integration points
- Feeds all C++ allocation traffic into the same allocator metadata used by heap reports and bug reports.
- Sized/aligned delete paths integrate with mismatch detection and allocator bookkeeping elsewhere in ASan.
- Complements the C allocator interception files by covering language-level operators.

## Risks
- Operator replacement rules are platform-specific; comments explicitly note historical issues on OS X.
- The file chooses to report OOM rather than throw `std::bad_alloc`, which may differ from strict standard-library expectations in some contexts.
- Export-name handling on Windows is ABI-sensitive and compiler-version-sensitive.

## Test/build signals
- Separate Apple/non-Apple and Windows/MSVC branches make platform build coverage important.
- Linker export pragmas on Windows and mangled-name interceptors on Apple are strong signals that integration tests should verify cross-DSO operator overriding.
