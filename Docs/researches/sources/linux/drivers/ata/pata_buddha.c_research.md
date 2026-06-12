# Research: sources/linux/drivers/ata/pata_buddha.c

## Purpose
`pata_buddha.c` is a legacy platform-style libata driver for Buddha, Catweasel, and X-Surf Amiga Zorro PATA hardware. It presents raw memory-mapped ATA register windows to libata, enforces fixed PIO operation, and handles board-specific IRQ acknowledgment differences.

## Important APIs and data structures
- The static base-offset tables `buddha_bases[]` and `xsurf_bases[]` define where each logical channel lives inside the Zorro memory window.
- `pata_buddha_data_xfer()` performs manual 16-bit PIO transfers with trailing-byte handling.
- `pata_buddha_set_mode()` forcibly marks every enabled device as PIO-only and does not attempt controller retiming.
- `pata_buddha_irq_check()` polls a board-specific byte for interrupt state.
- `pata_xsurf_irq_clear()` provides the extra IRQ acknowledge step needed for X-Surf.
- `pata_buddha_probe()` allocates the host, claims board memory, sets ATA register addresses for each port, and activates shared Amiga IRQ handling.

## Control flow
1. Probe starts from the Zorro bus match table and identifies Buddha, Catweasel, or X-Surf board type.
2. The driver requests the relevant memory regions, preserves unrelated drvdata on X-Surf, and allocates a host with two or three ports.
3. For each port, it selects the appropriate ops table, fills ATA I/O addresses directly, sets `ATA_FLAG_NO_IORDY`, and stores the IRQ-status port in `private_data`.
4. `ata_host_activate()` registers shared Amiga interrupt handling through `ata_sff_interrupt()`.
5. Removal just detaches the host; mode setup remains permanently PIO-only.

## Dependencies
The file depends on Zorro device enumeration, Amiga interrupt definitions, raw MMIO/PIO transfer primitives, and generic libata SFF handling. There is no DMA path.

## Integration points
It integrates with libata through `ata_sff_port_ops` plus custom `sff_data_xfer` and IRQ hooks, and with the Amiga platform via `IRQ_AMIGA_PORTS` and Zorro board IDs. The late init path also extends matching to X-Surf hardware conditionally.

## Risks
The driver assumes preconfigured hardware timing and intentionally refuses dynamic mode programming. Data movement is entirely software PIO, so throughput and CPU cost are limited. Board-specific memory layouts and IRQ semantics are hardcoded; any undocumented clone would be fragile.

## Test/build signals
Build signals are simple: one Zorro driver, a late-init helper for X-Surf, and no PM support. The main runtime signals are `ata_dev_info()` messages forcing PIO mode and successful interrupt polling/clearing on the different board types.
