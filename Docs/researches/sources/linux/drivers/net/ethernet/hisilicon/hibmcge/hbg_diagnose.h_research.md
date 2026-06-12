# Research: sources/linux/drivers/net/ethernet/hisilicon/hibmcge/hbg_diagnose.h

## Purpose
Declares the diagnostic message push entry point for the HIBMCGE service task.

## Important APIs/Data Structures
Exports `hbg_diagnose_message_push(struct hbg_priv *priv)`.

## Control Flow
No executable flow. The header defines that diagnostics are invoked against a live `hbg_priv` instance, leaving request detection and register writes to the implementation.

## Dependencies
Depends on `struct hbg_priv` being visible to including files through common HIBMCGE headers.

## Integration Points
Included by `hbg_main.c`, which calls the function from delayed service work.

## Risks
The header is small, but the single function forms the boundary between periodic service work and register-based firmware diagnostics. Signature drift affects the service path.

## Test/Build Signals
HIBMCGE link success confirms the prototype matches `hbg_diagnose.c`; runtime signal is that service work can call diagnostics without unresolved symbol or lock context issues.
