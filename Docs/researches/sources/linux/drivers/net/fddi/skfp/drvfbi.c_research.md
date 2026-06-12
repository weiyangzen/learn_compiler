# Research: sources/linux/drivers/net/fddi/skfp/drvfbi.c

## Purpose
This file contains board-dependent FBI adapter support for the SMT and LLC layers. It resets and stops the PCI card, reads hardware identity and MAC address data, services top-level MAC/PLC/timer interrupts, controls the optical bypass and LEDs, and provides small driver callbacks used by generic SMT/FDDI code.

## Important APIs/Data Structures
Public functions include `card_stop()`, `mac1_irq()`, `plc1_irq()`, `plc2_irq()`, `timer_irq()`, `pcm_get_s_port()`, `read_address()`, `init_board()`, `sm_pm_bypass_req()`, `sm_pm_bypass_present()`, `plc_clear_irq()`, `pcm_state_change()`, `rmt_indication()`, `llc_recover_tx()`, `driver_get_bia()`, `smt_start_watchdog()`, and `mac_do_pci_fix()`. The file also has local `card_start()`, `led_indication()`, and `smt_stop_watchdog()`.

Key data touched through `struct s_smc` includes `smc->hw.hw_state`, `hw_is_64bit`, `mac_ring_is_up`, watchdog state, physical/canonical/home FDDI addresses, per-port PMD type bytes, `smc->s.sas`, and `smc->mib.fddiSMTBypassPresent`.

## Control Flow
`init_board()` calls `card_start()`, reads the MAC address and connector/PMD type, then determines SAS/DAS and bypass presence from `B0_DAS`. `card_start()` stops the watchdog, quiesces FORMAC, resets card logic, clears PCI status error bits, releases resets, detects 64-bit hardware from PCI revision, initializes watermarks and watchdog reload, sets the interrupt mask, and leaves the card stopped. `card_stop()` performs the reverse reset and LED shutdown.

Interrupt handling is split by source. `mac1_irq()` handles FORMAC status-1 parity, underrun, abort, lock, and transmit-complete bits; serious conditions call `SMT_PANIC()`, while recoverable TX faults call `formac_tx_restart()` and `llc_restart_tx()`. `plc1_irq()` and `plc2_irq()` read PLC interrupt status for B and A respectively and pass it to `plc_irq()`. `timer_irq()` restarts the hardware timer and drains SMT timers.

LED indication is updated from PCM and RMT callbacks: green LEDs follow `PC8_ACTIVE` on each port, and the yellow LED indicates ring up/down.

## Dependencies
The implementation depends on `h/smc.h`, `h/supern_2.h`, `h/skfbiinc.h`, Linux `bitrev8()`, PCI config constants, and register macros such as `ADDR()`, `FM_A()`, `outp()`, `outpw()`, `outpd()`, `inp()`, and `inpw()`. It calls generic SMT/HWM functions such as `hwt_wait_time()`, `hwt_quick_read()`, `smt_timer_done()`, `plc_irq()`, `formac_tx_restart()`, `llc_restart_tx()`, and optional driver hooks `DRV_PCM_STATE_CHANGE()` and `DRV_RMT_INDICATION()`.

## Integration Points
Board initialization feeds the rest of SMT with station attachment type, bypass support, physical MAC addresses, and PMD metadata. ECM calls `sm_pm_bypass_req()` and `sm_pm_bypass_present()` while inserting or removing the station. PCM and RMT use the indication callbacks to update LEDs and forward OS-specific notifications. HWM transmit recovery relies on `llc_recover_tx()`.

## Risks
Register ordering is critical around reset, HPI/Master reset release, and BMU watermark setup. Address handling uses FDDI bit reversal; mixing canonical and physical formats can break matching or BIA reporting. `mac1_irq()` loops back to re-read status after TX restart, so persistent status bits can repeatedly re-enter recovery. Optical bypass operations are no-ops for SAS but still depend on correct `B0_DAS` state for DAS.

## Test/Build Signals
Build coverage requires PCI SKFP support and the board register definitions. Runtime signals include successful board reset, correct SAS/DAS and bypass detection, correct canonical/home address derivation with and without an override MAC, LED changes on PCM/RMT state changes, watchdog start/stop under non-debug builds, MAC status-1 TX recovery, and PLC/timer interrupt dispatch.
