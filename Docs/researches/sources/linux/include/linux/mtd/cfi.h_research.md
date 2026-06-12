# Research: sources/linux/include/linux/mtd/cfi.h

## Purpose
`mtd/cfi.h` defines Common Flash Interface query structures, command construction helpers, manufacturer IDs, fixup hooks, and variable-size flash operation interfaces for CFI NOR flash drivers.

## Important APIs/Data Structures
Important definitions include interleave support helpers, CFI device/interface constants, `struct cfi_ident`, extended query structures for Intel/AMD/Atmel and block/OTP/programming regions, command-set IDs, `struct cfi_private`, `cfi_build_cmd()`, `cfi_merge_status()`, query byte readers, `cfi_udelay()`, CFI query mode helpers, `cfi_read_pri()`, `struct cfi_fixup`, manufacturer IDs, `cfi_fixup()`, `varsize_frob_t`, and `cfi_varsize_frob()`.

## Control Flow
NOR flash drivers enter CFI query mode, read identification and extended query tables through map accessors, determine interleave/device width/command set, apply vendor fixups, build bus-width-aware commands, poll/merge status, and run variable-size operations over erase regions.

## Dependencies
It depends on delays, kernel types, bug checks, interrupt context helpers, MTD flashchip/map abstractions, CFI endian conversion, and execute-in-place support.

## Integration Points
Used by CFI NOR map drivers and command-set implementations for Intel, AMD, Atmel, and compatible flash chips.

## Risks
Interleave and endian handling are hardware-sensitive; wrong command construction can write or erase unintended flash. Query structures mirror on-chip byte layouts and must remain packed/ordered correctly. XIP paths constrain where code can execute.

## Test/Build Signals
Build signals include CFI command-set and map driver compilation across interleave/endian configs. Runtime signals include flash probe, query-table parsing, erase/write/read, status polling, vendor fixup application, and XIP-safe operation where enabled.
