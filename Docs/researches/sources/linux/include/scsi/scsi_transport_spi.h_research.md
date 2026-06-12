# Research: sources/linux/include/scsi/scsi_transport_spi.h

## Purpose
`scsi_transport_spi.h` defines the Parallel SCSI transport class attributes and negotiation helpers for SPI targets and hosts.

## Important APIs/Data Structures
- `struct spi_transport_attrs` stores negotiated and maximum period, offset, bus width, IU, DT, QAS, flow/streaming, training, precompensation, support flags, and domain-validation state.
- `enum spi_signal_type` identifies unknown, single-ended, LVD, and HVD signalling.
- `struct spi_host_attrs` stores host signalling.
- Accessor macros read and write target/host transport extension fields.
- `struct spi_function_template` defines get/set callbacks for negotiated transport parameters, signalling, binding denial, and sysfs visibility bits.
- Helper APIs attach/release transport, schedule or run domain validation, display transfer agreement, print/populate SPI messages, and populate tag messages.

## Control Flow
SPI drivers attach the transport, expose target negotiation attributes through sysfs, and use get/set callbacks to read or change synchronous transfer, width, IU, DT, QAS, and related settings. Domain validation can be scheduled for devices and serializes through the target DV mutex.

## Dependencies
The header depends on Linux transport class and mutex infrastructure plus SCSI target/device/host forward declarations.

## Integration Points
It integrates legacy parallel SCSI low-level drivers with the generic transport class and SCSI target storage extension area. Message population helpers are used to build negotiation messages for SPI phases.

## Risks
Negotiation settings are hardware-sensitive; invalid period/offset/width combinations can cause data corruption or bus instability. Domain validation state must be serialized. Sysfs visibility flags must correspond to implemented callbacks.

## Test/Build Signals
Build signals include SPI transport users. Runtime signals include sysfs negotiation attributes, domain validation scheduling/completion, correct PPR/SDTR/WDTR message construction, and accurate transfer agreement logging.
