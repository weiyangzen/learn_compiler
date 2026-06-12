# Research: sources/linux/arch/x86/include/asm/parport.h

## Purpose
Provides the x86-specific alias that maps the non-PCI parallel-port probe path onto the ISA-port discovery helper.

## Important APIs/Data Structures
- `parport_pc_find_nonpci_ports()` is the only substantive symbol: it simply forwards `autoirq` and `autodma` to `parport_pc_find_isa_ports()`.
- The undeclared-at-definition `parport_pc_find_isa_ports()` prototype documents that x86 still treats legacy non-PCI probing as an ISA concern.

## Control Flow
The control flow is trivial: non-PCI discovery is a direct tail-style forwarder to the ISA implementation.

## Dependencies
- Includes: none.
- Callable surface visible from this header includes `parport_pc_find_isa_ports`, `parport_pc_find_isa_ports`.

## Integration Points
- Used by the parallel-port driver stack when arch code needs to answer whether there is a distinct non-PCI probing strategy on x86.

## Risks
- Even tiny wrappers matter because callers may rely on the distinction between ISA and non-PCI naming for probe ordering or platform conditionals.

## Test/Build Signals
- Compile-time coverage is usually enough here; runtime issues would only appear in legacy parallel-port probing on x86.
