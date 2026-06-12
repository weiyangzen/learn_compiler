# Research: sources/llvm-project/libunwind/src/AddressSpace.hpp

## Purpose
This implementation header abstracts reading memory and locating unwind metadata for the local process address space.

## Important APIs/Data Structures
Key structures are `EHABIIndexEntry`, `UnwindInfoSections`, `LocalAddressSpace`, and ELF `dl_iterate_cb_data`. `LocalAddressSpace` provides typed memory reads, pointer/register reads, LEB128 decoders, DWARF encoded pointer decoding, `findUnwindSections`, `findOtherFDE`, and `findFunctionName`.

## Control Flow
Memory read helpers copy bytes from target addresses. `getEncodedP` decodes the value format, applies relative base adjustments, and handles indirect pointers. `findUnwindSections` chooses platform-specific discovery: dyld on Apple, linker symbols for bare-metal, PE section scanning on Windows DWARF, SEH/TBTable short-circuits, ARM exidx helpers, `_dl_find_object`, or `dl_iterate_phdr`.

## Dependencies
The file includes `libunwind.h`, `config.h`, `dwarf2.h`, `EHHeaderParser.hpp`, `Registers.hpp`, optional `dlfcn.h`, Windows/PSAPI, `<link.h>`, and optional `FrameHeaderCache.hpp`.

## Integration Points
Unwind cursor and parser code use `LocalAddressSpace` as a template parameter for fast same-process unwinding. `findUnwindSections` supplies DWARF, compact unwind, ARM EHABI, SEH, or traceback metadata locations to higher-level unwinding logic.

## Risks
This file is highly platform-conditional and sensitive to loader APIs. LEB128 and encoded pointer malformed inputs call `_LIBUNWIND_ABORT`, so corrupted unwind metadata can terminate the process. `_dl_find_object` lookup uses manual static caching without an explicit lock.

## Test/Build Signals
Platform-specific unwind tests, symbol name tests, and sanitizer runs are important. Build coverage must include Apple, ELF/dl_iterate_phdr, Windows, bare-metal, ARM EHABI, and AIX branches where possible.
