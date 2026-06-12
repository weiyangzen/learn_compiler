# Research: sources/linux/drivers/comedi/drivers/ssv_dnp.c

## Purpose
This file implements a small Comedi DIO driver for the SSV Embedded Systems DIL/Net-PC 1486 platform. It exposes 20 digital I/O channels backed by three hardware ports with non-uniform mode-register semantics.

## Important APIs/Data Structures
- There is no private device struct; the driver is stateless beyond the Comedi subdevice state.
- The key hardware interface is the chip setup/control index/data pair `CSCIR` and `CSCDR`, used to indirect through port mode and data registers.
- `dnp_dio_insn_bits()` handles reads and writes across ports A, B, and C, including the unusual bit placement for port C.
- `dnp_dio_insn_config()` translates Comedi input/output requests into mode-register bit changes for the correct port.

## Control Flow
- `dnp_attach()` allocates one DIO subdevice and initializes all ports as inputs.
- DIO writes in `dnp_dio_insn_bits()` split the Comedi state into port A, port B, and the upper nibble of port C, preserving the untouched lower port-C bits.
- Reads perform three indexed register fetches and repack the values into one 20-bit logical state.
- `dnp_dio_insn_config()` identifies the target port from the channel number, computes the appropriate mode-register bit position, updates the indirect mode register, and leaves unrelated bits intact.
- `dnp_detach()` restores all ports to input mode.

## Dependencies
- Depends on Comedi legacy attach and DIO helper APIs.
- Uses fixed system I/O ports that the file comments say are already reserved for the primary 8259, so it intentionally does not request a region.
- Uses raw `outb()/inb()` access through the indirect chip-setup interface.

## Integration Points
- Registers as a single-subdevice Comedi driver named `dnp-1486`.
- Exposes only DIO functionality; there is no interrupt, timer, or analog integration.
- The indirect register protocol and port-C bit remapping are the main hardware integration constraints for user-space DIO operations.

## Risks
- Driver status is marked `unknown`.
- Skipping I/O region allocation is intentional but unusual; it relies on platform assumptions and can be confusing during port-conflict debugging.
- Port C mode handling is subtle because only alternating bits in `PCMR` correspond to output enables; casual refactors can corrupt unrelated control bits.

## Test/Build Signals
- No dedicated tests are present.
- The implementation is compact and readable, which lowers maintenance risk, but there are no runtime self-checks beyond Comedi instruction flow.
