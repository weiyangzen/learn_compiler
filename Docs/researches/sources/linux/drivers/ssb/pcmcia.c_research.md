# Research: sources/linux/drivers/ssb/pcmcia.c

## Purpose
Implements SSB access over PCMCIA/CardBus-style devices, including core/segment switching, register read/write operations, optional block I/O, CIS-derived invariants, raw SPROM sysfs access, and PCMCIA hardware setup.

## Important APIs/Data Structures
`ssb_pcmcia_ops` provides the SSB bus operations table. Core helpers include `ssb_pcmcia_switch_coreidx()`, `ssb_pcmcia_switch_segment()`, and `select_core_and_segment()`. SPROM helpers include `ssb_pcmcia_sprom_read_all()`, `ssb_pcmcia_sprom_write_all()`, `ssb_sprom_show()`, and `ssb_sprom_store()`. Invariant parsing uses `pcmcia_loop_tuple()` callbacks to fill `struct ssb_init_invariants`, `struct ssb_sprom`, and `struct ssb_boardinfo`.

## Control Flow
Register access first selects the requested SSB core and 0/1 memory segment under `bus->bar_lock`, then performs byte/word MMIO. Initialization runs `ssb_pcmcia_hardware_setup()`, initializes SPROM state, and creates the `ssb_sprom` device attribute. Invariant retrieval fetches the MAC address from `CISTPL_FUNCE`, then parses vendor-specific tuples. SPROM store parses common hex data, enables SPROM writing, writes every word with delay/progress logging, disables write access, and returns status.

## Dependencies
Depends on PCMCIA config-space accessors, CIS tuple APIs, SSB core definitions, MMIO helpers, delay/sleep primitives, Ethernet address sizing, and common SPROM attribute code in `sprom.c`. Optional block I/O depends on `CONFIG_SSB_BLOCKIO`.

## Integration Points
Used by SSB bus registration for PCMCIA hosts. `scan.c` calls the core/segment switching helpers while enumerating PCMCIA-attached backplanes. The sysfs SPROM file delegates show/store to common SPROM code but supplies PCMCIA-specific raw operations.

## Risks
Core/segment switching loops can time out and all register reads fall back to all-ones values on failure. `ssb_pcmcia_sprom_check_crc()` is a TODO returning success, so SPROM writes are not actually CRC-protected here. Long SPROM writes are power-loss sensitive. Block I/O computes `addr` before `select_core_and_segment()` mutates `offset`, which deserves scrutiny if segment-one offsets are used.

## Test/Build Signals
No local build was run for this research note. Build signals are the Kconfig/Makefile selection path for `sources/linux/drivers/ssb/pcmcia.c`, successful compilation under the relevant config, and runtime probe logs from the bus/device registration path.
