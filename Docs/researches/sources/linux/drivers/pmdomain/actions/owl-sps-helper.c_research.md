# Research: sources/linux/drivers/pmdomain/actions/owl-sps-helper.c

## Purpose
`owl-sps-helper.c` provides the shared low-level power-gate register helper for Actions Semi Owl SPS hardware.

## Important APIs/Data Structures
The exported API is `owl_sps_set_pg(void __iomem *base, u32 pwr_mask, u32 ack_mask, bool enable)`. It operates on the SPS power-gate control register at offset `OWL_SPS_PG_CTL`.

## Control Flow
The helper reads the control register, returns immediately if the acknowledgement bit already matches the requested state, sets or clears the requested power bit, writes the register, then polls every 50 microseconds for up to roughly 5 ms for the acknowledgement mask to match. After success it waits another 10 microseconds before returning.

## Dependencies
It depends on MMIO accessors, delay helpers, bit masks supplied by callers, and the public declaration in `linux/soc/actions/owl-sps.h`.

## Integration Points
`owl-sps.c` calls this helper from generic PM-domain power-on/off callbacks. The symbol is exported GPL so other Owl SPS consumers can share the same register sequencing.

## Risks
Polling assumes the ack bit semantics match `enable`; SoC variants with different ack behavior need correct masks from their domain table. Timeout returns `-ETIMEDOUT` but leaves the control bit in the requested state. There is no locking in the helper, so concurrent callers sharing the same register must be serialized by the provider or hardware design.

## Test/Build Signals
Build coverage requires `CONFIG_OWL_PM_DOMAINS_HELPER`. Runtime validation should exercise both no-op and transition paths, ack timeout handling, and on/off cycles for each domain bit mask used by the SPS provider.
