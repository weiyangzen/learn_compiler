# Research: sources/llvm-project/libunwind/include/libunwind.h

## Purpose
This is the primary public libunwind API header, compatible with the traditional libunwind interface. It defines error codes, context/cursor/proc-info types, public unwinding functions, register numbering enums, and pointer-authentication annotations.

## Important APIs/Data Structures
Core types are `unw_context_t`, `unw_cursor_t`, `unw_addr_space_t`, `unw_regnum_t`, `unw_word_t`, `unw_fpreg_t`, and `unw_proc_info_t`. Core functions include `unw_getcontext`, `unw_init_local`, `unw_step`, register get/set, `unw_resume`, `unw_get_proc_info`, `unw_get_proc_name`, and `unw_strerror`. The many enums define architecture-specific register numbers.

## Control Flow
Preprocessor logic sets availability attributes, optional pointer-authentication qualifiers, cursor alignment, and architecture-specific register definitions. Function declarations expose the C ABI implemented by libunwind sources.

## Dependencies
The header includes `__libunwind_config.h`, `<stdint.h>`, and `<stddef.h>`, with optional Apple availability and ptrauth headers.

## Integration Points
Implementation files and users include this header for both public ABI and shared type layouts. `AddressSpace.hpp` also uses pointer-authentication macros on unwind-section fields.

## Risks
This header is ABI-sensitive: changing struct layouts, enum values, or function signatures can break consumers. Register enum coverage is broad and architecture-specific, so additions must preserve existing numbering.

## Test/Build Signals
Compiling libunwind and downstream unwinding users validates declarations. ABI and register tests are needed for stronger guarantees than compile-only coverage.
