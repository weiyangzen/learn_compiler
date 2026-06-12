# Research: sources/linux/net/batman-adv/bat_iv_ogm.h

## Purpose
`bat_iv_ogm.h` declares the initialization entry point for the BATMAN IV OGM routing algorithm.

## Important APIs/Data Structures
The only declared API is `batadv_iv_init(void)`. Algorithm operation structures and packet handling are private to `bat_iv_ogm.c`.

## Control Flow
The header has no executable flow. BATMAN-adv module initialization calls `batadv_iv_init`, which registers the OGM receive handler and algorithm ops.

## Dependencies
It includes `main.h` for BATMAN-adv core types and init context.

## Integration Points
The main BATMAN-adv initialization code includes this header to activate BATMAN IV. Since BATMAN IV is unconditionally included by the Makefile when BATMAN_ADV is enabled, no stub variant is needed.

## Risks
The narrow API is intentionally low risk, but any signature change must match module init call sites. If initialization ordering changes, algorithm registration and packet handler registration must remain synchronized.

## Test/Build Signals
Build signal is successful linkage of `batadv_iv_init`. Runtime signal is availability of `BATMAN_IV` in routing algorithm dumps and active handling of `BATADV_IV_OGM` packets.
