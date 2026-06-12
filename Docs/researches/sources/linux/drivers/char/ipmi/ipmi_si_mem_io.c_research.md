# Research: sources/linux/drivers/char/ipmi/ipmi_si_mem_io.c

## Purpose
Provides the memory-mapped register backend for the IPMI system-interface layer. It turns a populated `struct si_sm_io` into usable byte-oriented accessors and claims/releases the MMIO resources needed by a KCS/SMIC/BT transport.

## Important APIs/data structures
- `ipmi_si_mem_setup(struct si_sm_io *io)`: validates `addr_data`, selects `inputb`/`outputb` helpers from `regsize`, requests each register region, ioremaps the whole span, and installs `io->io_cleanup`.
- `struct si_sm_io`: consumes `addr_data`, `regsize`, `regspacing`, `regshift`, `io_size`, `dev`; produces callback fields and cleanup hooks.
- Access helpers: `intf_mem_inb/outb`, `intf_mem_inw/outw`, `intf_mem_inl/outl`, optional `mem_inq/outq`.

## Control flow
- Setup rejects missing base addresses and unsupported register widths.
- It requests each register separately because firmware may describe disjoint reservations.
- It computes a minimal `mapsize`, calls `ioremap()`, and leaves teardown to `mem_cleanup()`.
- Cleanup unmaps the mapping and releases every per-register memory claim.

## Dependencies
- Linux MMIO helpers from `<linux/io.h>`.
- IPMI SI definitions from `ipmi_si.h`.

## Integration points
- Called by bus discovery code such as PCI/platform probing when `addr_space` is memory-based.
- Supplies the register access callbacks used later by the SI state machines.

## Risks
- Wrong `regsize`, `regspacing`, or `regshift` silently points the higher-level state machine at the wrong bytes.
- Partial `request_mem_region()` failure relies on precise rollback to avoid leaked reservations.

## Test/build signals
- Build signal is the optional `readq` path plus standard MMIO helpers.
- Runtime signals are setup failures returning `-ENODEV`, `-EINVAL`, or `-EIO`, and warnings for invalid register size.
