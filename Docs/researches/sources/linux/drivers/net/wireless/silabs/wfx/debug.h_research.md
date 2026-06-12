# Research: sources/linux/drivers/net/wireless/silabs/wfx/debug.h

## Purpose
`debug.h` declares WFX debugfs initialization and symbolic name lookup helpers used in tracing and error messages.

## Important APIs/Data Structures
It declares `wfx_debug_init()`, `wfx_get_hif_name()`, `wfx_get_mib_name()`, and `wfx_get_reg_name()`, with only `struct wfx_dev` forward-declared.

## Control Flow
Probe calls `wfx_debug_init()` after `ieee80211_register_hw()`. HIF TX and debug code call the name helpers when reporting command, MIB, or register identifiers.

## Dependencies
The header is intentionally lightweight and depends only on declarations supplied by `debug.c` and trace-list definitions compiled there.

## Integration Points
It integrates debugfs setup into `main.c` and human-readable diagnostics into HIF command sending and traces.

## Risks
If symbol maps fall out of sync with HIF/MIB definitions, diagnostics become misleading though runtime behavior is unchanged.

## Test/Build Signals
Signals include successful compilation of debug and HIF code and readable symbolic names in logs/traces.
