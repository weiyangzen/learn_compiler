# Research: sources/linux/drivers/rapidio/switches/idt_gen3.c

## Purpose
`idt_gen3.c` supports IDT RXS Gen.3 Serial RapidIO switches. It implements Gen.3-specific route-table access, hot-swap port-write setup, error handling through port soft reset, shutdown-time port-write suppression, and RapidIO driver registration.

## Important APIs/Data Structures
- Register constants cover EM port-write status/control/route, device interrupt enable, per-port PLM control, per-port port-write enables, broadcast L2 route entries, and per-port L2 route entries.
- `idtg3_switch_ops` implements `.add_entry`, `.get_entry`, `.clr_table`, `.em_init`, and `.em_handle`.
- `idtg3_id_table` matches `RIO_DID_IDTRXS1632` and `RIO_DID_IDTRXS2448`.
- Driver callbacks include probe, remove, and shutdown.

## Control Flow
- Probe installs switch ops under the switch lock and, when enumerating, disables hierarchical routing because the existing scanner uses flat 8-bit destIDs.
- Route add writes broadcast L2 entries for the global table or a specific per-port table after validating table and destID bounds.
- Route get substitutes the ingress port table for the missing global table, reads an L2 entry, and maps drop-packet entries to `RIO_INVALID_ROUTE`.
- Route clear fills either all broadcast entries or all entries in one per-port table with `RIO_RT_ENTRY_DROP_PKT`.
- `idtg3_em_init()` disables device interrupt assertion, disables port-write generation during setup, clears stale per-port events, enables OK-to-uninitialized and uninitialized-to-OK notifications, routes port-writes toward the ingress port, re-enables port-write transmission, and sets link timeout.
- `idtg3_em_handler()` treats link-down as removal and, for link-up with error-stopped bits, toggles the per-port soft reset bit and waits for port recovery.
- Shutdown disables repeated Gen.3 port-write generation if the target destID is this enumerator.

## Dependencies
- RapidIO core and private `../rio.h` for switch ops and route wrappers.
- RapidIO register definitions and ID constants.
- Common port-write processing in `rio.c`.
- Enumeration state `rdev->do_enum`, `rdev->em_efptr`, `rdev->phys_efptr`, and `rdev->swpinfo`.

## Integration Points
- Supplies switch ops to the core route API and scanner.
- EM initialization is triggered by `rio-scan.c`; EM handling is triggered by `rio_inb_pwrite_handler()`.
- Shutdown integrates with the RapidIO driver model to stop persistent hardware notifications.

## Risks
- Only 8-bit route destIDs are accepted; larger fabrics are not supported by this driver path.
- Port soft reset is appropriate for insertion but explicitly noted as incomplete for cable/link bounce ackID realignment.
- Repeated port-write suppression depends on reading target destID format correctly.
- Global route behavior is emulated through broadcast writes and ingress-table reads, which may surprise generic route-table consumers.

## Test/Build Signals
- Built when `CONFIG_RAPIDIO_RXS_GEN3` selects `idt_gen3.o`.
- Driver registration occurs at `device_initcall`.
- Hardware tests should cover binding, flat routing, hot insertion/removal events, error-stopped recovery, and shutdown without repeated port-write storms.
