# Research: sources/linux/drivers/comedi/drivers/dac02.c

## Purpose
`dac02.c` is a legacy Comedi driver for Keithley/Metrabyte DAC-02 compatible ISA boards. It provides two analog output channels with jumper-selected output ranges.

## Important APIs/data structures
- `das02_ao_ranges`: exported set of supported unipolar, bipolar, current-loop, and external-reference range options.
- `dac02_ao_insn_write()`: immediate AO write path with bipolar encoding conversion.
- `dac02_attach()`: legacy manual-configuration attach path.

## Control flow
- `dac02_attach()` validates and reserves the configured I/O region, allocates one AO subdevice, sets its capabilities, and allocates software readback storage.
- `dac02_ao_insn_write()` iterates over provided samples, stores each value in readback, converts bipolar values to complementary offset binary, then writes the DAC LSB and MSB registers. The DAC is double-buffered, so the MSB write latches the output.

## Dependencies
- Core Comedi legacy attach infrastructure from `comedidev.h`.
- Manual I/O-base configuration through `comedi_devconfig`.
- Standard port I/O byte writes.

## Integration points
- Registered with `module_comedi_driver()` rather than PCI auto-config.
- Integrates with Comedi readback storage so applications can retrieve the last requested output value.
- Range semantics are documented in comments because hardware jumper selection happens on the I/O connector, not in software.

## Risks
- The active range is determined by wiring/jumpers and cannot be verified by the driver, so the range table reflects supported possibilities rather than detected configuration.
- The board is legacy ISA-style hardware with a manually configured base address, increasing setup fragility.
- Readback is purely software state.

## Test/build signals
- Source metadata lists status as `unknown`, which is the main confidence caveat.
- The code path is very small and direct, so build confidence is higher than runtime confidence.
- A simple attach plus per-range AO write/readback test would cover nearly the entire implementation, but no in-file tests exist.
