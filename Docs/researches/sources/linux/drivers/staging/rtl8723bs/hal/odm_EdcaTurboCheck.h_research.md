# Research: sources/linux/drivers/staging/rtl8723bs/hal/odm_EdcaTurboCheck.h

## Purpose
`odm_EdcaTurboCheck.h` declares the ODM EDCA turbo state and functions used by the watchdog.

## Important APIs/Data Structures
- `struct edca_t` stores whether turbo EDCA is active, whether the current state is downlink-biased, and the previous traffic index.
- Functions: `odm_EdcaTurboCheck()`, `ODM_EdcaTurboInit()`, and `odm_EdcaTurboCheckCE()`.

## Control Flow
The header establishes the init/check cycle: initialize `edca_t`, then periodically run the check function to select or restore EDCA parameters.

## Dependencies
It requires driver integer and boolean types through the ODM include stack.

## Integration Points
`dm_odm_t` embeds `edca_t` as `DM_EDCA_Table`. `odm.c` calls the init and check functions, and the implementation writes MAC EDCA registers.

## Risks
`bIsCurRDLState` is exposed but not meaningfully updated in the local implementation, so consumers should not assume it reflects current traffic direction. The header has no enum for traffic index values; those come from other driver headers.

## Test/Build Signals
Build validates prototype consistency. Runtime behavior is validated by the C implementation through EDCA parameter writes and restoration.
