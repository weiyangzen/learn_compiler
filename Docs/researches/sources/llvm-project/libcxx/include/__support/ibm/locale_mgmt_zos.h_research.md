# Research: sources/llvm-project/libcxx/include/__support/ibm/locale_mgmt_zos.h

## Purpose

Declares the z/OS locale-management compatibility surface for libc++ builds on `__MVS__`, including locale masks, the `locale_t` backing structure, and POSIX-like locale object functions.

## Important APIs and Data Structures

- Types and traits: `locale_struct`
- Functions/operators/helpers: `newlocale`, `freelocale`, `uselocale`
- Macros/constants: `_LC_MAX`, `_NCAT`, `_CATMASK`, `LC_COLLATE_MASK`, `LC_CTYPE_MASK`, `LC_MONETARY_MASK`, `LC_NUMERIC_MASK`, `LC_TIME_MASK`, `LC_MESSAGES_MASK`, `LC_ALL_MASK`

## Control Flow

The declarations are only active for `__MVS__`; inside that gate the header defines category masks, `locale_struct`, and POSIX-like prototypes. Conditional surface: `_LIBCPP___SUPPORT_IBM_LOCALE_MGMT_ZOS_H`, `defined(__MVS__)`, `__cplusplus`, `__cplusplus`.

## Dependencies

Direct includes are `<locale.h>`, `<string>`. The visible portability gates and ABI/standard-version switches are `_LIBCPP___SUPPORT_IBM_LOCALE_MGMT_ZOS_H`, `defined(__MVS__)`, `__cplusplus`, `__cplusplus`. These dependencies keep the header tied to libc++ configuration macros, compiler builtins, and the C or platform headers named above.

## Integration Points

Integrated by libc++ platform support on z/OS, especially chrono, locale, and thread sleep facilities that expect POSIX-like names even when the system C library lacks them.

## Risks

Platform assumptions are the main risk: z/OS availability, ABI types such as `timespec64`, and exact semantics of `sleep`, `usleep`, locale categories, or assembler constraints must stay aligned with IBM system headers.

## Test and Build Signals

Build signals are z/OS-target libc++ header builds and platform tests for chrono time, sleeps, and locale creation/destruction. Runtime signals include valid negative-input handling, interruption/remainder behavior, and locale APIs linking on `__MVS__`.
