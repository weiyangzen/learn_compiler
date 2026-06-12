# Research: sources/llvm-project/libunwind/src/Unwind_AIXExtras.cpp

## Purpose

`Unwind_AIXExtras.cpp` provides AIX-only support for extracting function names and offsets from AIX traceback tables. It augments generic libunwind symbol/name lookup where AIX stores unwind-relevant metadata adjacent to function code rather than in the same DWARF or compact-unwind format used elsewhere.

## Important APIs and Data Structures

The file defines `libunwind::getFuncNameFromTBTable(uintptr_t Pc, uint16_t &NameLen, unw_word_t *Offset)`. It parses the AIX `tbtable` structure from `<sys/debug.h>`, including optional fields such as parameter info, traceback-table offset, handler mask, control info, and the function-name payload.

## Control Flow

Starting at the supplied PC, the function scans forward until it finds the zero word that precedes the traceback table. It casts the following bytes to `tbtable`, rejects entries without `name_present`, skips optional fields according to traceback-table flags, computes the start-IP-relative offset if `has_tboff` is present, then returns a pointer to the function name and its length.

## Dependencies

The implementation is compiled only under `_AIX`. It includes `AddressSpace.hpp`, `config.h`, `libunwind_ext.h`, and `<sys/debug.h>`, and it assumes the AIX traceback table layout and alignment rules.

## Integration Points

The returned name and offset feed libunwind's AIX function-name lookup path, backing APIs such as `unw_get_proc_name`. It is related to AIX traceback-table unwinding enabled by `_LIBUNWIND_SUPPORT_TBTAB_UNWIND` in `config.h`.

## Risks

The scan assumes a valid function body and reachable traceback table; bad PCs can make it inspect invalid memory. Optional-field skipping must match AIX ABI evolution exactly. Offset calculation depends on `has_tboff` semantics and word sizes.

## Test and Build Signals

Build signal is successful AIX compilation. Runtime coverage comes from AIX-specific tests such as `aix_signal_unwind.pass.sh.S`, which independently parses traceback-table names and validates stack frames, plus `aix_runtime_link.pass.cpp` for AIX runtime linking.
