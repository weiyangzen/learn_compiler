# Research: sources/linux/drivers/net/ethernet/dec/tulip/pnic.c

## Purpose
`pnic.c` contains Lite-On 82c168 PNIC-specific link negotiation and media timer logic for the Tulip driver. It handles the chip's internal NWay status register, link-pass/link-fail interrupts, CSR6 media mode changes, and an overflow recovery path for receive refill.

## Important APIs/Data Structures
The file exports `pnic_do_nway()`, `pnic_lnk_change()`, and `pnic_timer()`. These use `struct tulip_private`, `dev->if_port`, `tp->csr6`, `tp->nwayset`, `tp->medialock`, and `tp->full_duplex`. Hardware access is through normal Tulip CSRs plus PNIC-specific register `0xB8`.

Important bit sources are `TPLnkFail` and `TPLnkPass` from CSR5/CSR7, `tulip_media_cap[]` media flags, and `medianame[]` for diagnostics.

## Control Flow
`pnic_do_nway()` reads register `0xB8`, interprets negotiated ability bits while ignoring baseT4, chooses `dev->if_port`, sets `tp->nwayset`, builds a new CSR6 value for 10M or 100M and duplex, programs CSR12 and sometimes `0xB8`, then restarts Rx/Tx if CSR6 changed.

`pnic_lnk_change()` handles interrupt-driven link transitions. On link fail, it switches CSR7 interest from fail to pass and, unless using external MII, restarts internal autonegotiation if negotiation is absent or stale. On link pass, it either checks MII duplex under `tp->lock` or calls `pnic_do_nway()`, then switches CSR7 interest back to fail.

`pnic_timer()` is the periodic monitor. If interrupts were disabled because the interrupt handler overflowed work, it skips link checks and later refills Rx buffers under disabled IRQ. Otherwise, it checks MII duplex for MII media or reads CSR12/CSR5/`0xB8` for internal media. It handles remote fault by restarting negotiation, completes negotiation when ability bits are present, and alternates between 10baseT and 100baseTx on link beat failure unless media is locked.

## Dependencies
The file depends on `tulip.h`, jiffies timing helpers, interrupt control, register I/O, and shared Tulip helpers: `tulip_check_duplex()`, `tulip_restart_rxtx()`, `tulip_refill_rx()`, and `tulip_tbl[]`.

## Integration Points
`tulip_core.c` installs `pnic_timer` in `tulip_tbl[LC82C168]` and assigns `pnic_lnk_change` when `HAS_PNICNWAY` is set. `tulip_up()` seeds LC82C168 media state and may call `pnic_do_nway()` if a link-pass status is already present. The interrupt path can call the link-change hook and can also rely on the timer's overflow recovery branch.

## Risks
The PNIC internal NWay logic is register-specific and uses magic CSR6/CSR12/`0xB8` constants. Misinterpreting link bits can cause media flapping or an incorrect duplex setting. The overflow recovery branch disables the device IRQ and refills receive buffers from timer context, so locking and interrupt ordering are important. Timer intervals vary from 1 second to 60 seconds, which can hide races or delay recovery on real hardware.

## Test/Build Signals
Build coverage comes from `tulip_tbl` selecting `pnic_timer` and `tulip_core.c` assigning `pnic_lnk_change`. Runtime signals include debug logs for PNIC autonegotiated status, link changed state, timer PHY status, link beat failure, and software timer wakeup. Tests should exercise internal PNIC NWay, external MII, forced media, link loss/recovery, and Rx refill after interrupt work overflow.
