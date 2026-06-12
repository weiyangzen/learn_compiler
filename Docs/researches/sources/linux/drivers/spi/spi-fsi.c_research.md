# Research: sources/linux/drivers/spi/spi-fsi.c

## Purpose
`spi-fsi.c` provides an SPI controller exposed behind an IBM FSI2SPI bridge. It registers one SPI controller per available child node under an FSI device and sends SPI operations by programming 64-bit FSI SPI sequencer registers through a 32-bit bridge command/data interface.

## Important APIs/Data Structures
`struct fsi2spi` stores the underlying `struct fsi_device` and a mutex serializing bridge accesses. `struct fsi_spi` stores the SPI controller device, bridge pointer, and per-controller base offset. `struct fsi_spi_sequence` builds an eight-byte sequencer program. Constants define bridge registers, SPI engine registers, sequencer opcodes, status/error bits, and maximum TX/RX sizes.

## Control Flow
Probe first verifies the FSI root mux is routed to SPI, allocates the bridge, then iterates available child nodes. Each child with a `reg` property receives a half-duplex SPI host with controller-specific base address and `transfer_one_message`.

Bridge register reads and writes are serialized by `bridge->lock`: writes load DATA0/DATA1 then CMD with the write bit; reads write CMD then fetch DATA0/DATA1. Each bridge command checks FSI2SPI status. For each SPI message, the driver checks the mux, initializes the SPI engine, builds a sequence selecting the slave, shifting out the TX bytes, optionally shifting in a following RX transfer or combining a second TX transfer, and deselecting the slave. It writes the sequence register, then feeds TX data or drains RX data in up to eight-byte chunks while polling status with a timeout.

## Dependencies
The driver depends on the FSI core, OF child enumeration, jiffies/timeouts, mutexes, bitfield helpers, and the SPI core. It uses big-endian conversion for FSI command/data words.

## Integration Points
The FSI device ID table binds engine ID `0x23`. Child nodes define individual SPI controllers through their `reg` offsets and available children for chip-select count. The controller advertises half-duplex operation and a maximum transfer size of eight bytes, matching RX sequencer limits.

## Risks
The sequencer has strict ordering: every operation must start with TX, and RX can only follow TX. TX is limited to 40 bytes and RX to eight bytes. Timeouts are one second per poll loop phase, and reset is attempted after SPI status errors. Mux misconfiguration returns `-ENOLINK`/`-ENODEV`, so board setup is critical. Message patterns outside the sequencer assumptions fail with `-EINVAL`.

## Test/Build Signals
Build requires FSI and SPI support. Runtime signs include successful mux checking, child controller registration, no `"Error with FSI2SPI interface"` logs, and no TX/RX timeout. Tests should cover simple write commands, write-then-read register transactions, two-TX-transfer sequencing, invalid oversized transfers, and recovery after injected status errors.
