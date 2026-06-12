# Research: sources/llvm-project/libunwind/src/config.h

## Purpose

`config.h` is libunwind's internal platform and build-mode configuration header. It defines which unwind formats and APIs are enabled, how symbols are exported, how diagnostics work, and how internal data structures are validated against public ABI storage.

## Important APIs and Data Structures

Important macros include `_LIBUNWIND_SUPPORT_COMPACT_UNWIND`, `_LIBUNWIND_SUPPORT_DWARF_UNWIND`, `_LIBUNWIND_SUPPORT_SEH_UNWIND`, `_LIBUNWIND_SUPPORT_TBTAB_UNWIND`, `_LIBUNWIND_BUILD_ZERO_COST_APIS`, `_LIBUNWIND_BUILD_SJLJ_APIS`, `_LIBUNWIND_EXPORT`, `_LIBUNWIND_HIDDEN`, `_LIBUNWIND_WEAK_ALIAS`, `_LIBUNWIND_ABORT`, and logging/trace macros. The C++ `check_fit` template verifies internal type sizes against `unw_context_t` and `unw_cursor_t` storage.

## Control Flow

Preprocessor branches classify Apple, Windows, baremetal, Bionic/EHABI, AIX, Haiku, and generic ELF-like systems, then enable matching unwind mechanisms and dynamic loader discovery. Later branches configure return-address trace injection, symbol aliases, SJLJ/zero-cost API availability, allocation strategy for remembered DWARF states, and debug logging behavior.

## Dependencies

The header includes standard C headers and generated/public `__libunwind_config.h`. It depends on target macros, build definitions such as `_LIBUNWIND_HIDE_SYMBOLS`, `_LIBUNWIND_IS_BAREMETAL`, `_LIBUNWIND_ARM_EHABI`, and `NDEBUG`.

## Integration Points

Nearly every libunwind source includes this file. It controls which code in `libunwind.cpp`, architecture assembly, DWARF parsing, SEH, EHABI, and AIX paths is compiled and how those symbols are exposed to users and language runtimes.

## Risks

Wrong feature selection can disable the only unwind format for a target or compile mutually incompatible paths. Alias visibility affects ABI compatibility. Allocation macro choices can create leaks or stack overuse. Logging macros must avoid runtime initialization hazards in low-level unwinding.

## Test and Build Signals

Signals include multi-platform CMake configuration, successful builds for DWARF/SEH/EHABI/AIX/Apple modes, and tests that exercise weak aliases, `unw_strerror`, dynamic FDE registration, frame caches, and remembered-state cleanup.
