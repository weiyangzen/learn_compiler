# Research: sources/linux/tools/perf/trace/beauty/pkey_alloc.c

## Purpose
Formats `pkey_alloc` access-right flags and masks ignored init arguments when appropriate.

## Important APIs/Data Structures
Provides `syscall_arg__scnprintf_pkey_alloc_access_rights` over generated `pkey_alloc_access_rights_array.c` and uses `PKEY_*` constants.

## Control Flow
The access-right value is decoded as a bitmask. The formatter also uses syscall argument masking semantics so irrelevant values do not clutter trace output where the ABI ignores them.

## Dependencies
Depends on generated PKEY arrays from asm-generic mman headers and perf beauty helpers.

## Integration Points
Integrated into perf trace decoding for protection-key allocation syscalls.

## Risks
Protection-key support is architecture dependent, and new access bits require regenerated tables.

## Test/Build Signals
Build signal is generated array compilation. Runtime signal is `PKEY_DISABLE_*` style output for nonzero access rights.
