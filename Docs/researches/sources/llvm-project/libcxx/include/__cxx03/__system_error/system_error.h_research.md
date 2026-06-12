# Research: sources/llvm-project/libcxx/include/__cxx03/__system_error/system_error.h

## Purpose
Declares `std::system_error`, the exception type carrying an `error_code`, and internal throw helpers for libc++.

## Important APIs/Data Structures
Defines `class system_error : public runtime_error` with constructors accepting `error_code`, integer/category pairs, optional strings or C strings, destructor, and `code()`. Declares `__throw_system_error(int, const char*)` and an inline overload taking `error_code`.

## Control Flow
Constructors build a runtime_error message from the supplied error code and user text in out-of-line implementations. The inline throw helper either throws when exceptions are enabled through the ABI function or calls `_LIBCPP_VERBOSE_ABORT` when exceptions are disabled.

## Dependencies
Includes `error_category`, `error_code`, verbose abort support, `stdexcept`, and `string`.

## Integration Points
Used throughout libc++ to report OS and threading errors. It bridges low-level `error_code` values with standard exceptions and no-exceptions abort behavior.

## Risks
Exception/no-exception behavior is configuration-sensitive. Message formatting and exported constructors are ABI-visible. Throw helpers must not be used in contexts where abort-on-no-exceptions would be unacceptable unless intended.

## Test/Build Signals
Runtime tests should cover every constructor family, `code()` preservation, `what()` content at a high level, and throw helper behavior under exceptions. No-exception builds should verify abort diagnostics where testable.
