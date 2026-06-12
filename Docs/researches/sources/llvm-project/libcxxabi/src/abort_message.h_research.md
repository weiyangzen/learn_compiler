# Research: sources/llvm-project/libcxxabi/src/abort_message.h

## Purpose
Declares the fatal diagnostic helper and defines libc++abi's internal assertion macro.

## Important APIs/Data Structures
Declares hidden noreturn C function `__abort_message` with printf-format checking. Defines `_LIBCXXABI_ASSERT(expr, msg)` unless already provided.

## Control Flow
The assertion macro evaluates the expression and, on failure, calls `::__abort_message("%s:%d: %s", __FILE__, __LINE__, msg)`.

## Dependencies
Includes public `cxxabi.h` for visibility/noreturn macros. The implementation is in `abort_message.cpp`.

## Integration Points
Included by demangler, guard implementation, exception storage, and handler code for fatal checks.

## Risks
The assertion macro is always active where used unless overridden; it does not follow `NDEBUG`. Calling it in low-level runtime code can be dangerous if formatting or abort-message dependencies recurse.

## Test/Build Signals
Compile-time format checking catches mismatched arguments. Runtime assertion failures produce file/line diagnostics before aborting.
