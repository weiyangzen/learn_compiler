# Research: sources/gcc/libstdc++-v3/testsuite/20_util/temporary_buffer.cc

## Purpose
Legacy regression test for the deprecated temporary buffer utilities `std::get_temporary_buffer` and `std::return_temporary_buffer`.

## Important APIs/data structures
- `std::get_temporary_buffer<T>`.
- `std::return_temporary_buffer`.
- `std::pair<junk*, std::ptrdiff_t>` as the returned allocation/capacity pair.
- `VERIFY` for basic contract checks.

## Control flow
- `main()` requests a temporary buffer for five `junk` objects.
- If the returned size is non-zero, it asserts the pointer is non-null.
- Otherwise, it asserts allocation failure is reported by a null pointer.
- It always returns the buffer via `std::return_temporary_buffer`.

## Dependencies
- Public header: `<memory>`.
- Testsuite header: `testsuite_hooks.h`.
- Hosted environment requirement via `dg-require-effective-target hosted`.

## Integration points
- Keeps deprecated pre-PMR allocation utilities covered in the testsuite, especially across language modes where deprecation warnings matter.
- Exercises only the observable contract, not object construction inside the buffer.

## Risks
- The test is intentionally weak: comments note that actual construction/use of objects in the buffer is left as `XXX`.
- Because allocation can legally fail, a large class of allocator issues would not be detected if the result size is zero on constrained environments.

## Test/build signals
- Hosted-only runtime test.
- DejaGnu expects deprecation warnings in C++17 mode at both API call sites.
- Runtime `VERIFY` checks only confirm pointer/size coherence.
