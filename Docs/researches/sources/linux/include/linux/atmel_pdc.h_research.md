# Research: sources/linux/include/linux/atmel_pdc.h

## Purpose
This header defines common Peripheral Data Controller (PDC) register offsets and transfer-control bits for Atmel/AT91 peripherals.

## Important APIs and Data Structures
Macros define receive/transmit pointer and counter registers (`ATMEL_PDC_RPR`, `RCR`, `TPR`, `TCR`), next-buffer registers (`RNPR`, `RNCR`, `TNPR`, `TNCR`), transfer control/status registers (`PTCR`, `PTSR`), enable/disable bits for RX/TX transfer, and `ATMEL_PDC_SCND_BUF_OFF` for the offset between first and second buffer register groups.

## Control Flow
There is no executable flow. Peripheral drivers program first and next buffer pointer/count registers, enable or disable transfers via `PTCR`, and inspect `PTSR` as needed.

## Dependencies
The header has no includes and exports numeric register constants only. It depends on callers having mapped the relevant peripheral base and using appropriate I/O accessors.

## Integration Points
Atmel peripheral drivers use these constants when configuring PDC-backed DMA-like transfers for serial, SSC, or other AT91 peripherals.

## Risks
Register offsets are relative to a peripheral base, so wrong base selection will corrupt unrelated registers. Transfer enable/disable bits are shared in one control register; callers must avoid writing unintended bits. Buffer count and pointer programming must obey hardware ordering.

## Test and Build Signals
Build signals are Atmel peripheral drivers including this header. Runtime signals include successful RX/TX PDC transfers, correct next-buffer rollover, and clean enable/disable behavior during stop or error paths.
