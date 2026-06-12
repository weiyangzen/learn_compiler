# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/nic/otx2_ptp.h

## Purpose

`otx2_ptp.h` declares the PTP lifecycle and conversion APIs shared between the PTP implementation and the NIC driver paths that report or consume hardware timestamps.

## Important APIs and Data Structures

Inline conversion helpers are `otx2_ptp_convert_rx_timestamp`, `otx2_ptp_convert_tx_timestamp`, and `cn10k_ptp_convert_timestamp`. The OTX2 Rx conversion treats the raw value as big-endian, OTX2 Tx conversion returns the value unchanged, and CN10K conversion composes nanoseconds from upper seconds and lower nanoseconds fields.

Declared APIs are `otx2_ptp_init`, `otx2_ptp_destroy`, `otx2_ptp_clock_index`, and `otx2_ptp_tstamp2time`.

## Control Flow

Probe code initializes PTP through `otx2_ptp_init`, stores the resulting state in `pfvf->ptp`, and later reports the PHC index through ethtool. Packet timestamp consumers can convert raw hardware timestamps through callbacks selected by `otx2_ptp.c` or through `otx2_ptp_tstamp2time`. Remove paths call `otx2_ptp_destroy`.

## Dependencies

The header expects Linux time constants and byte-order helpers to be available through the surrounding include graph. It forward-uses `struct otx2_nic`, whose full definition is in `otx2_common.h`.

## Integration Points

`otx2_ptp.c` implements the declared functions and assigns the inline conversion helpers into `struct otx2_ptp`. `otx2_pf.c` manages lifecycle and hardware timestamp configuration. `otx2_ethtool.c` uses `otx2_ptp_clock_index` for timestamp capability reporting.

## Risks

Timestamp format differs by device generation. Using the wrong converter will produce plausible but incorrect nanosecond values. `otx2_ptp_convert_rx_timestamp` type-puns through a big-endian pointer, so callers must pass a full 64-bit raw timestamp value with the expected memory representation.

## Test and Build Signals

Build signals are successful inclusion from PF, ethtool, and PTP implementation files. Runtime signals include correct Rx and Tx timestamp values on OTX2 hardware, correct CN10K/CN20K timestamp conversion, valid PHC index reporting, and `-ENODEV` behavior when PTP is absent.
