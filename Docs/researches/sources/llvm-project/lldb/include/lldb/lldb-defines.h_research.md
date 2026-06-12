# Research: sources/llvm-project/lldb/include/lldb/lldb-defines.h

## Purpose
Provides core LLDB preprocessor constants and macros for invalid IDs, architecture aliases, register numbers, watchpoint flags, option sets, path sizes, and deprecation annotations.

## Important APIs/Data Structures
Important macros include `LLDB_INVALID_*` sentinels, breakpoint/watchpoint validity tests, generic register numbers, `LLDB_ARCH_DEFAULT*`, option-set masks, `UNUSED_IF_ASSERT_DISABLED`, and `LLDB_DEPRECATED`.

## Control Flow
There is no runtime control flow; the header supplies compile-time constants and macro predicates used by many APIs.

## Dependencies
Includes `lldb/lldb-types.h` and conditionally defines integer max constants when absent.

## Integration Points
This is a foundational include for LLDB object identifiers, address handling, register APIs, command options, and ABI-facing values.

## Risks
Macro constants are globally visible and can conflict with system headers if guards are wrong. Sentinel values must match typedef widths. Validity macros evaluate arguments directly, so callers should avoid side effects.

## Test/Build Signals
Build coverage across platforms is the main signal. Tests should indirectly exercise invalid-address/ID handling, watchpoint flag validation, and option-set masks.
