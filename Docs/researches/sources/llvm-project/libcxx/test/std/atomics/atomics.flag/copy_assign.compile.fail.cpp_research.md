# Research: sources/llvm-project/libcxx/test/std/atomics/atomics.flag/copy_assign.compile.fail.cpp

## Purpose
This libc++ atomics test verifies that `std::atomic_flag` copy assignment is deleted by intentionally assigning one flag to another.

## Important APIs/Data Structures
- Primary API: deleted `atomic_flag& operator=(const atomic_flag&)`.
- `std::atomic_flag` is the only atomic object type under test.
- Commented standard synopsis in the file names these declarations: struct atomic_flag, atomic_flag& operator=(const atomic_flag&) = delete;.
- Runtime variants use `assert` to check the flag's boolean transition behavior.

## Control Flow
- `main` creates two flags and attempts `f = f0`; the expected signal is a compile-time rejection.
- Successful runtime cases return `0`; compile-fail cases intentionally stop at the type-system boundary.

## Dependencies
- Standard headers used here: atomic, cassert.
- Test support dependency: none beyond the standard library and libc++ test support headers visible in the file.

## Integration Points
- Runs under libc++'s `test/std/atomics/atomics.flag` suite.
- Covers both member functions and C-compatible free functions where applicable.
- Volatile overload coverage matters for legacy atomic APIs and for deprecation-sensitive implementation paths.

## Risks
- The test is intentionally ill-formed; accidental success would indicate an ABI/API regression in `atomic_flag` copy semantics.
- Most runtime cases are single-threaded, so ordering arguments are checked for API acceptance and local state behavior rather than cross-thread synchronization effects.

## Test/Build Signals
- Negative compile test: success is a compiler rejection of the intentionally invalid operation.
- No explicit lit UNSUPPORTED/XFAIL/REQUIRES metadata appears in this file.
