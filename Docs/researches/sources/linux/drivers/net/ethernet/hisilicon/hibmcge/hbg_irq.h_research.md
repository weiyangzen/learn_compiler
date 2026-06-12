# Research: sources/linux/drivers/net/ethernet/hisilicon/hibmcge/hbg_irq.h

## Purpose
Declares HIBMCGE IRQ initialization.

## Important APIs/Data Structures
Exports `hbg_irq_init(struct hbg_priv *priv)`.

## Control Flow
No executable flow. The header exposes the IRQ setup step used by the main initialization sequence.

## Dependencies
Requires `struct hbg_priv` from common driver headers.

## Integration Points
Included by `hbg_main.c` for init ordering and by diagnostic/debug code that also references IRQ-related state through common structures.

## Risks
Small boundary; signature drift would break probe-time IRQ setup.

## Test/Build Signals
Successful HIBMCGE compilation and probe-time vector allocation are the relevant signals.
