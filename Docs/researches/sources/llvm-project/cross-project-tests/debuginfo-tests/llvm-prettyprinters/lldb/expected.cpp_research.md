# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/llvm-prettyprinters/lldb/expected.cpp

## Purpose

`expected.cpp` is a focused LLDB data-formatter fixture for `llvm::Expected<T>`. It creates successful `Expected` values for primitive, pointer, reference, templated value, and templated reference storage so debugger pretty-printer tests can stop at a known point and inspect each representation.

## Important APIs/Data Structures

- `llvm::Expected<T>` from `llvm/Support/Error.h` is instantiated with `int`, `int *`, `int &`, `SmallVector<int, 2>`, and `SmallVector<int, 2> &`.
- `llvm::SmallVector<int, 2>` supplies a templated inline-storage value for formatter coverage.
- Calls to `static_cast<bool>` force the `Expected` objects through the success-state API and keep them live for debug inspection.

## Control Flow

`main()` constructs each `Expected` value in sequence, checks its truth value, then calls `puts("Break here")`. The debugger test sets or reaches that marker after all fixture variables exist and before they go out of scope.

## Dependencies

The file depends on LLVM ADT and Support headers plus the C library `puts`. It is intended to be compiled with debug information and run under LLDB from the surrounding pretty-printer lit tests.

## Integration Points

The named locals are the integration contract with LLDB formatter scripts and `.test` files in the same test directory. They exercise the formatter against direct storage, pointer storage, and `std::reference_wrapper`-backed reference storage.

## Risks

The fixture is sensitive to `Expected` implementation layout and local variable optimization; insufficient debug info or optimization could hide values. Changes to `SmallVector` or `Expected` internals may require expected debugger output updates even if runtime behavior is unchanged.

## Test/Build Signals

The source has no `RUN` lines itself; the local suite only treats `.test` files as lit tests. A useful signal is that LLDB stops at `Break here` and can format all five `Expected*` locals without reporting an error state.
