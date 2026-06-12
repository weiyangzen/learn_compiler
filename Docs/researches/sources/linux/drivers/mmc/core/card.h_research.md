# Research: sources/linux/drivers/mmc/core/card.h

## Purpose
Provides private MMC card helpers for state flags, identification, fixup matching, and quirk accessors used across MMC, SD, SDIO, and block code.

## Important APIs/Data Structures
- `mmc_card_name()`, `mmc_card_id()`, and `mmc_dev_to_card()` map card structures to names/devices.
- State bits such as `MMC_STATE_PRESENT`, `MMC_STATE_READONLY`, `MMC_STATE_BLOCKADDR`, `MMC_CARD_REMOVED`, and capacity flags describe card lifecycle and addressing.
- `struct mmc_fixup` and macros like `MMC_FIXUP`, `SDIO_FIXUP`, and `SDIO_FIXUP_COMPATIBLE` define device-specific workarounds.
- Inline helpers add/remove quirks and query quirk flags such as broken CMD23, long read time, broken cache flush, and disabled card-detect.

## Control Flow
The header does not run standalone code. During card detection, protocol code sets card state flags and applies fixup tables. Block and core code then query these flags to choose addressing, timeouts, erase/discard support, polling behavior, cache handling, and recovery workarounds.

## Dependencies
Includes the public `<linux/mmc/card.h>` definition of `struct mmc_card`. Several macros also reference SDIO IDs and public MMC quirk constants.

## Integration Points
Used by bus registration, core request logic, protocol attach files, SDIO handling, and block I/O. It is the common vocabulary for private card state throughout `drivers/mmc/core`.

## Risks
Quirk helpers directly mutate `card->quirks`, so an incorrect fixup can globally change runtime behavior for a card. State macros are simple bit operations without locking; callers must update them in safe contexts. Device matching fields in `struct mmc_fixup` are broad, so fixup table mistakes can affect unrelated cards.

## Test/Build Signals
Compile coverage comes from all MMC core users of card state and quirk helpers. Runtime signals include correct card names/IDs in logs, expected SDHC/SDXC/SDUC or eMMC behavior from state flags, and hardware-specific quirks changing block/core decisions only for intended devices.
