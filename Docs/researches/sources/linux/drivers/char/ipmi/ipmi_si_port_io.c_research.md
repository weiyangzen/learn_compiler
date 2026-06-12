# Research: sources/linux/drivers/char/ipmi/ipmi_si_port_io.c

## Purpose
Provides the x86-style port-I/O backend for SI-based IPMI interfaces by wiring `struct si_sm_io` to `inb/inw/inl` and `outb/outw/outl` operations plus port reservation cleanup.

## Important APIs/data structures
- `ipmi_si_port_setup(struct si_sm_io *io)`: validates base address, selects port accessors by `regsize`, requests each port/register independently, and installs `io->io_cleanup`.
- `struct si_sm_io`: supplies addressing geometry and receives callback pointers.
- Access helpers: `port_inb/outb`, `port_inw/outw`, `port_inl/outl`.

## Control flow
- Setup rejects null base addresses and unsupported register sizes.
- It claims each register separately to tolerate firmware tables that reserve non-contiguous ports.
- Successful setup leaves future teardown to `port_cleanup()`, which releases every claimed port span.

## Dependencies
- Linux port-I/O helpers from `<linux/io.h>`.
- SI definitions from `ipmi_si.h`.

## Integration points
- Used by PCI/platform SI probing when BAR/resource type is `IORESOURCE_IO`.
- Produces the byte-level accessors consumed by the transport state machines.

## Risks
- Misdescribed `regspacing` or `regshift` will misaddress the hardware without local sanity checks.
- Partial reservation failure must be unwound correctly to avoid leaked regions.

## Test/build signals
- Build signal is conditional usability on architectures with I/O port support.
- Runtime signals are `dev_warn()` for invalid register sizes and `-EIO` if any requested port cannot be claimed.
