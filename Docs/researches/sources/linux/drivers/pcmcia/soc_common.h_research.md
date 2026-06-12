# Research: sources/linux/drivers/pcmcia/soc_common.h

## Purpose
Defines shared declarations, timing constants, and debug helpers for SoC PCMCIA socket drivers.

## Important APIs/data structures
Defines `struct skt_dev_info` for variable-length socket arrays and `struct soc_pcmcia_timing` for IO, common memory, and attribute access speeds. Declares core helpers for socket initialization, add/remove, GPIO request, CF socket state, regulator setting, and timing aggregation.

## Control flow
No standalone flow exists. Constants such as `SOC_PCMCIA_IO_ACCESS`, default memory timings, and `SOC_PCMCIA_POLL_PERIOD` drive behavior in `soc_common.c` and processor-specific timing code.

## Dependencies
Includes clock, CPU frequency, CISTPL, and public `<pcmcia/soc_common.h>` definitions. Debug macros depend on `CONFIG_PCMCIA_DEBUG`.

## Integration points
Included by SA11xx, SA1111, PXA2xx, and board glue files to share the same socket object and callback contract.

## Risks
The header encodes PC Card timing defaults and aliases `iostschg`/`iospkr` onto battery-voltage fields; users must respect memory-card versus IO-card semantics. Polling period affects detection latency and overhead.

## Test/build signals
Build success across SoC PCMCIA drivers validates the shared API. Runtime indicators include debug output when enabled and expected default timing values in SoC socket status.
