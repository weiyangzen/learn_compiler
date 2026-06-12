# Research: sources/linux/drivers/pcmcia/pcmcia_resource.c

## Purpose
This file implements 16-bit PCMCIA resource allocation and device activation. It validates memory resources, allocates and releases I/O ports and memory windows, reads/writes card configuration registers, chooses IRQs, enables/disables card functions, and provides driver-callable fixups for I/O width and Vpp.

## Important APIs/data structures
- Exported resource APIs include `pcmcia_validate_mem()`, `pcmcia_find_mem_region()`, `pcmcia_read_config_byte()`, `pcmcia_write_config_byte()`, `pcmcia_map_mem_page()`, `pcmcia_fixup_iowidth()`, `pcmcia_fixup_vpp()`, `pcmcia_release_window()`, `pcmcia_enable_device()`, `pcmcia_request_io()`, `pcmcia_request_irq()`, `pcmcia_request_window()`, and `pcmcia_disable_device()`.
- Internal helpers include `alloc_io_space()`, `release_io_space()`, `pcmcia_access_config()`, `pcmcia_release_configuration()`, and `pcmcia_setup_irq()`.
- `config_t` holds per-function resource state and lock flags; socket fields `io[]`, `win[]`, `pcmcia_irq`, and `lock_count` track shared hardware resources.

## Control flow
I/O requests validate socket presence and unlocked config state, allocate one or two port ranges through socket `resource_ops->find_io()`, request parent resources when present, and mark `CONFIG_IO_REQ`. Memory window requests validate size/alignment, choose a free socket window, allocate dynamic memory when needed, program `set_mem_map()`, return a resource with encoded window index, and optionally request it under `iomem_resource`. `pcmcia_enable_device()` applies Vpp and socket flags, enables IRQ/speaker/I/O-card modes, writes CIS configuration registers such as COR/CCSR/ESR/IOBASE/IOSIZE, programs active I/O maps, locks configuration, and increments socket lock count. Disable releases windows, configuration, I/O, and requested IRQs. IRQ setup prefers unused ISA IRQs when probing is enabled, then shared ISA IRQs, then socket PCI IRQ.

## Dependencies
The file depends on socket resource ops, low-level CIS memory access from `cistpl.c`, PCMCIA CIS register definitions, Linux resource management, IRQ request/free APIs, PCI resource namespace for memory windows, and optional `CONFIG_PCMCIA_PROBE` ISA IRQ probing.

## Integration points
Client drivers call these APIs during probe/remove and PM. `ds.c` checks cleanup state when drivers unbind. Socket drivers provide `set_socket()`, `set_io_map()`, `set_mem_map()`, and resource backends. CIS helper output in `pcmcia_cis.c` seeds the requested resource sizes and flags consumed here.

## Risks
Resource lifetime is split across request, enable, disable, and release paths; drivers that skip `pcmcia_disable_device()` leave `_irq`, `_io`, `_locked`, or `_win` flags and trigger warnings in `ds.c`. `pcmcia_access_config()` requires `CONFIG_LOCKED`, so config registers are inaccessible before enable. ISA IRQ probing temporarily requests IRQs and tracks `pcmcia_used_irq`; cleanup must balance setup. Window flags encode the window number in resource bits, so corrupt flags can release or remap the wrong window.

## Test/build signals
Build into the `pcmcia` module. Runtime signals include successful I/O and memory resource allocation, configured COR and I/O maps after `pcmcia_enable_device()`, working IRQ assignment/request, clean removal without resource-leak warnings, and correct fallback to PCI IRQ when ISA probing fails or is disabled.
