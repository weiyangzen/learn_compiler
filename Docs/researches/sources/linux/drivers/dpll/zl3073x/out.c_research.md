# Research: sources/linux/drivers/dpll/zl3073x/out.c

## Purpose
This file caches and updates ZL3073x output block configuration, including divisor, width, eSync/N-div parameters, phase compensation, and output mode.

## Important APIs/Data Structures
The exported APIs are `zl3073x_out_state_fetch()`, `zl3073x_out_state_get()`, and `zl3073x_out_state_set()`. The underlying state is `struct zl3073x_out` from `out.h`, divided into mutable config and invariant control fields.

## Control Flow
Fetch first reads direct output control, then under `multiop_lock` opens the output mailbox window, reads mode, divisor, width, eSync period/width, and phase compensation, and validates that divisor-related fields are non-zero. Set rejects invariant-field changes, compares cached config against requested config, then under the mailbox lock writes only the changed fields and commits the mailbox window.

## Dependencies
The file depends on `core.h` register helpers, `out.h` inline decoders, and output register definitions in `regs.h`.

## Integration Points
`dpll.c` uses this module to implement output frequency changes, output eSync control, output phase adjustment, and output-pin enablement semantics via helpers in `core.h`.

## Risks
Zero divisor or zero eSync period from hardware is treated as invalid and aborts fetch, which is appropriate but means corrupted hardware state blocks driver startup. The setter assumes mailbox writes are atomic enough that updating changed fields then issuing WR commit preserves consistency.

## Test/Build Signals
Runtime signals include correct output pin registration, correct reported output frequencies, successful phase/eSync changes, and lack of mailbox errors. Compile-time coverage is straightforward.
