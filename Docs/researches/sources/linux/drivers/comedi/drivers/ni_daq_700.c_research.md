# Research: sources/linux/drivers/comedi/drivers/ni_daq_700.c

## Purpose
This PCMCIA driver exposes the DAQCard-700 as one fixed-direction DIO subdevice plus one analog-input subdevice. The implementation is synchronous and polling-based; the assigned IRQ is deliberately unused.

## Important APIs/data structures
- `range_daq700_ai` defines the three supported bipolar AI ranges.
- `daq700_dio_insn_bits()` merges writable low-byte outputs with readable high-byte inputs.
- `daq700_dio_insn_config()` hard-codes channels 0-7 as outputs and 8-15 as inputs by forcing `s->io_bits = 0x00ff`.
- `daq700_ai_eoc()` interprets status registers for completion, overflow, or no-data conditions.
- `daq700_ai_rinsn()` programs channel mode/range, triggers conversions, polls for completion, and returns offset-binary data normalized into Comedi’s expected coding.
- `daq700_ai_config()` applies the board’s default startup state.

## Control flow
- `daq700_auto_attach()` enables the PCMCIA function, stores the assigned I/O base, allocates two subdevices, sets up DIO, sets up AI, and calls `daq700_ai_config()`.
- Each AI read instruction configures differential mode from `AREF_DIFF`, writes the range/mode register, selects the channel, waits for mux settling, then loops conversion-by-conversion using `comedi_timeout()`.
- DIO instructions never reconfigure hardware direction; they only reflect the fixed board layout.

## Dependencies
- Uses `comedi_pcmcia.h` for PCMCIA enable/disable and auto-config.
- Depends on generic Comedi timeout helpers and simple ISA-style port I/O.
- No other local files in this subset are referenced.

## Integration points
- Registered as `ni_daq_700` plus a PCMCIA probe/remove wrapper.
- The driver maps one physical board into exactly two subdevices with no optional features.
- Analog reference mode is inferred directly from `insn->chanspec` and converted into board `CMD_R3` bits.

## Risks
- IRQ availability is irrelevant because the file does not use interrupts; users could assume otherwise from PCMCIA resource assignment.
- The status-bit interpretation in `daq700_ai_eoc()` is terse and hardware-specific, so unusual transient states collapse into `-EBUSY`, `-ENODATA`, or `-EOVERFLOW`.
- DIO direction is immutable despite going through `insn_config`, which may surprise generic callers.

## Test/build signals
- Build signal: PCMCIA Comedi module with manufacturer/card match table.
- Runtime signal: attach succeeds only if PCMCIA I/O allocation works and two subdevices can be created.
- No in-file tests exist; operational validation is simple synchronous AI reads, correct bipolar data munging, and fixed DIO direction behavior.
