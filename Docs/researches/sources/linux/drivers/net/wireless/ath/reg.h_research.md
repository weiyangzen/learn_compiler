# Research: sources/linux/drivers/net/wireless/ath/reg.h

## Purpose
`reg.h` defines shared Atheros register offsets and bit masks used by hardware helpers and key-cache code.

## Important APIs and Data Structures
The header defines MAC/counter registers (`AR_MIBC`, `AR_STA_ID0/1`, `AR_BSSMSKL/U`, `AR_TFCNT`, `AR_RFCNT`, `AR_RCCNT`, `AR_CCCNT`) and key table addressing macros (`AR_KEYTABLE`, `AR_KEYTABLE_KEY0` through `KEY4`, `TYPE`, `MAC0`, `MAC1`). It also defines key type values, key table size, reserved entries, valid bit, and antenna/type masks.

## Control Flow
There is no control flow. The macros are used by callers to compute MMIO register addresses and field values.

## Dependencies
The header has no includes and depends only on preprocessor arithmetic. Consumers supply register read/write functions.

## Integration Points
`hw.c` uses station/BSSID/counter registers. `key.c` uses key table offsets and type constants. Other ath hardware drivers may include the same header for shared register layout.

## Risks
Register offsets and key-table stride are hardware ABI constants; incorrect changes can write to wrong hardware addresses. Key table companion offset assumptions in `key.c` rely on `AR_KEY_CACHE_SIZE` and table layout here.

## Test and Build Signals
Build signal is clean macro expansion in register users. Hardware validation includes correct key programming, counter reads, and BSSID mask behavior.
