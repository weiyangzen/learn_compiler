# Research: sources/linux/drivers/net/ethernet/dec/tulip/pnic2.c

## Purpose
`pnic2.c` implements Lite-On PNIC-II autonegotiation and link-change handling. It documents PNIC-II-specific CSR6, CSR12, and CSR14 bit meanings and translates negotiated partner capabilities into Tulip MAC mode settings.

## Important APIs/Data Structures
The exported functions are `pnic2_timer()`, `pnic2_start_nway()`, and `pnic2_lnk_change()`. They operate on `struct tulip_private` fields including `sym_advertise`, `lpar`, `nway`, `nwayset`, `mediasense`, `medialock`, `full_duplex`, and `csr6`.

CSR12 provides autonegotiation state, link partner capabilities, and 10/100 link status bits. CSR14 stores advertisement and autonegotiation enable bits. CSR6 stores port selection, PCS/SCR/TTM, full duplex, and Tx/Rx enable bits. The file uses Tulip status bits such as `TPLnkFail`.

## Control Flow
`pnic2_timer()` is minimal: it logs CSR12 at high debug levels and rearms itself for 60 seconds.

`pnic2_start_nway()` builds CSR14 from `tp->sym_advertise`, enabling advertised 100FD, 100HD, 10FD via CSR6 bit 9, and 10HD. It sets link test and autonegotiation enable bits, marks NWay state in `tp`, masks CSR6 down to safe PNIC-II bits, puts the chip into NWay mode with Tx/Rx stopped, writes CSR14 and CSR6, delays, then writes CSR12 autonegotiation state bits to start negotiation.

`pnic2_lnk_change()` reads CSR12 on a link interrupt. If an NWay negotiation finished with state `0x5000`, it intersects partner capabilities with `sym_advertise`, chooses the best media in priority order 100FD, 100HD, 10FD, 10HD, sets duplex, disables CSR14 autonegotiation enable, builds CSR6 for the selected 10/100 port and duplex, writes CSR13, and starts Rx/Tx. If negotiation failed, it disables autonegotiation and falls back to 10baseT half duplex. Later branches detect blown 100M or 10M links and restart NWay unless media is locked.

## Dependencies
The file includes `tulip.h` and Linux delay helpers. It calls `tulip_start_rxtx()`, `tulip_restart_rxtx()`, `timer_delete_sync()`, `add_timer()`, and uses `RUN_AT()`, `medianame[]`, and `tulip_debug`.

## Integration Points
`tulip_core.c` installs `pnic2_timer` in the PNIC2 chip table, starts NWay during `tulip_up()`, enables autonegotiation/link interrupts, and assigns `tp->link_change = pnic2_lnk_change`. The private ioctl path can trigger `pnic2_start_nway()` through virtual PHY 32 autonegotiation reset.

## Risks
The mode programming relies on masks copied from sparse hardware documentation. A wrong CSR6 or CSR14 mask can preserve or clear reserved bits incorrectly. Link failure handling deletes and re-adds the shared timer inside link-change context, so timer lifetime ordering matters. Autonegotiation fallback to 10baseT half duplex is conservative but may leave capable links underperforming. The timer itself only logs and does not repair state.

## Test/Build Signals
Build signals are the `tulip.h` prototypes and PNIC2 entries in `tulip_core.c`. Runtime signals include logs for restarting PNIC2 autonegotiation, CSR6 entry state, negotiated media, autonegotiation failure, link beat state, and default fallback. Validation should cover all four advertised modes, link partner mismatch, forced media with `medialock`, and repeated link loss while at 100M and 10M.
