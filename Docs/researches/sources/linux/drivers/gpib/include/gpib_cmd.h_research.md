# Research: sources/linux/drivers/gpib/include/gpib_cmd.h

## Purpose
This header centralizes IEEE-488/GPIB command byte constants and small helpers for address construction and command-group classification.

## Important APIs/data structures
`enum cmd_byte` defines command messages such as `GTL`, `SDC`, `GET`, `TCT`, `LLO`, `DCL`, `SPE`, `SPD`, `LAD`, `UNL`, `TAD`, `UNT`, `SAD`, `PPE`, and `PPD`. Inline helpers include `gpib_address_restrict()`, `MLA()`, `MTA()`, `MSA()`, `gpib_address_equal()`, and command group predicates such as `in_listen_address_group()` and `in_talk_address_group()`.

## Control flow
There is no stateful control flow. The helpers transform addresses into command bytes and classify received/sent command bytes by fixed bit masks.

## Dependencies
It includes `<linux/types.h>` for fixed-width integer types and otherwise stands alone.

## Integration points
gpib_common and board helper libraries use this file to create bus commands and interpret pass-through command bytes. The listed NEC7210 and TMS9914-based drivers indirectly depend on the command definitions through `gpibP.h`.

## Risks
Address restriction maps primary address 31 back to zero, which matches the helper's intent but can surprise callers expecting explicit invalid-address errors. Classification helpers operate on raw bytes and do not apply `gpib_command_mask`, so callers should mask if upper bits may be set.

## Test/build signals
Build signal is header inclusion across gpib_common. Behavioral validation includes correct MLA/MTA/MSA generation and correct serial/parallel poll command handling in command-transfer paths.
