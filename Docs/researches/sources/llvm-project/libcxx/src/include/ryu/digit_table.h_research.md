# Research: sources/llvm-project/libcxx/src/include/ryu/digit_table.h

## Purpose

`digit_table.h` adapts Ryu's expected two-digit lookup table name to libc++'s existing integer conversion table. It avoids duplicating decimal digit-pair storage while keeping the imported Ryu code close to the MSVC/upstream naming.

## Important APIs and Data Structures

- `__DIGIT_TABLE` is an inline constexpr reference to `__itoa::__digits_base_10`.
- The referenced table contains packed decimal digit pairs used for fast decimal output.

## Control Flow

This file has no runtime control flow. Including it binds the Ryu-local name `__DIGIT_TABLE` to libc++'s shared table so digit emission code can copy two characters at a time.

## Dependencies

The header includes `<__charconv/tables.h>` for `__itoa::__digits_base_10` and `<__config>` for libc++ namespace macros.

## Integration Points

Ryu float and double conversion code uses `__DIGIT_TABLE` during decimal digit generation. The table is shared with libc++ integer charconv internals, keeping digit formatting behavior and storage centralized.

## Risks

The alias assumes the layout expected by Ryu matches libc++'s `__digits_base_10` table. If the charconv table representation changes, Ryu digit emission must be audited. Because this is a reference alias, namespace or lifetime changes in the underlying table can break builds.

## Test and Build Signals

Build signals include successful compilation of Ryu headers with `<__charconv/tables.h>`. Test signals include float and double `to_chars` output with many two-digit chunks, plus integer charconv tests to ensure the shared table remains compatible.
