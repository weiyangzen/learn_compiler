# Research: sources/linux/drivers/net/ethernet/8390/stnic.c

## Purpose

`stnic.c` is a SuperH SolutionEngine-specific driver for the National Semiconductor DP83902A ST-NIC. It hardcodes the platform address/IRQ model, installs a fixed or BIOS-provided MAC address, and connects SH7750-specific register/dataport access routines to the generic 8390 core.

## Important APIs and Data Structures

- `stnic_eadr` is the fallback Ethernet address, optionally replaced by `sh_bios_get_node_addr()`.
- `stnic_dev` stores the single netdev instance for module cleanup.
- `STNIC_READ()` and `STNIC_WRITE()` access byte registers through 16-bit physical bus cycles at `PA_83902`.
- `STNIC_DELAY()` provides platform-specific delay by reading from uncached memory.
- `stnic_reset()`, `stnic_get_hdr()`, `stnic_block_input()`, and `stnic_block_output()` are the 8390 callbacks.
- The driver uses `ei_netdev_ops` directly for standard 8390 netdev behavior.

## Control Flow

`stnic_probe()` exits unless running on a SolutionEngine (`MACH_SE`). It allocates an 8390 netdev, obtains or installs the MAC address, sets `base_addr` and `IRQ_STNIC`, assigns `ei_netdev_ops`, requests the IRQ, fills 8390 state for 16-bit access and platform endianness, installs transfer callbacks, resets and initializes the NIC stopped through `stnic_init()`, applies the message level, registers the netdev, and stores the global pointer.

Reset toggles `PA_83902_RST`. Header reads program remote-DMA registers and read two 16-bit words from `PA_83902_IF`, unpacking status, next page, and count according to CPU endianness. RX and TX block routines program remote-DMA registers and move data through the 16-bit interface, rounding odd lengths to even. Cleanup unregisters the netdev, frees the IRQ, and frees the netdev.

## Dependencies

The file depends on SuperH platform headers (`mach-se/mach/se.h`, `asm/machvec.h`, optional `asm/sh_bios.h`), low-level physical addresses (`PA_83902`, `PA_83902_IF`, `PA_83902_RST`), netdevice/etherdevice APIs, interrupts, delays, and `8390.h`.

## Integration Points

- Module init/exit are `stnic_probe()` and `stnic_cleanup()`.
- The generic 8390 core enters through `ei_netdev_ops`, `ei_interrupt`, and `NS8390_init()`.
- Hardware resources are not discovered through a bus; they are fixed by the SolutionEngine platform definitions.

## Risks

- The fallback MAC address is hardcoded and the file explicitly notes it should be set by the user; duplicate MACs are possible without BIOS support.
- The driver supports only one global device instance.
- Fixed physical address access bypasses modern resource discovery and mapping patterns.
- Endianness handling is manual in header and data paths.
- The inspected source contains an apparent extra opening brace in `stnic_block_input()`, a high-priority build risk if present in the active source.

## Test and Build Signals

Build coverage requires SuperH SolutionEngine platform headers and ST-NIC configuration. Probe should be tested on `MACH_SE` and non-`MACH_SE` paths, with and without BIOS MAC retrieval. Runtime signals include successful IRQ request, stopped 8390 initialization, netdev registration, open/close through generic 8390 ops, RX/TX through the 16-bit interface, odd-length packet handling, and cleanup of the single global device.
