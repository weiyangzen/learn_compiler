# Research: sources/linux/drivers/scsi/isci/phy.c

## Purpose

`phy.c` implements ISCI PHY hardware initialization, SAS/SATA link-training state transitions, PHY event and unsolicited-frame handling, power-grant handling, link reset/stop/resume operations, libsas PHY initialization, and libsas PHY control callbacks.

## Important APIs and Data Structures

The file implements the `phy.h` API: `sci_phy_construct`, `sci_phy_initialize`, `sci_phy_start`, `sci_phy_stop`, `sci_phy_reset`, `sci_phy_resume`, `sci_phy_setup_transport`, `sci_phy_event_handler`, `sci_phy_frame_handler`, `sci_phy_consume_power_handler`, address/protocol/linkrate getters, `isci_phy_init`, and `isci_phy_control`.

Key data structures are `struct isci_phy`, the PHY state table, SCU transport-layer and link-layer register blocks, SAS identify frames, SATA device-to-host FIS data, `struct sci_phy_cap`, and the libsas `asd_sas_phy`/`sas_phy` objects used for control and event counter reporting.

## Control Flow

Initialization programs the transport layer with an invalid STP RNI and STP write-data prefetch, then programs link-layer identity, source SAS address, PHY ID, OOB reset, advertised PHY capabilities and parity, spin-up/ALIGN timings, AFE lookup controls, max link rate, SAS PHY timeout adjustments, and optional arbitration timeout. The PHY then moves to stopped.

Starting stops/suspends the protocol engine, starts OOB, clears previous protocol state, and enters the starting substates. OSSP events choose the SAS path (`SCI_PHY_SUB_AWAIT_SAS_SPEED_EN`) or SATA path (`SCI_PHY_SUB_AWAIT_SATA_POWER`). SAS speed events move to identify-frame wait; SATA speed events move to signature-FIS wait. Link failures and identify timeouts restart training and may adjust TXCOMSAS timeout.

Unsolicited SAS identify frames are dword-swapped, stored under the libsas frame lock, and drive either final ready for expander PHYs or a SAS power wait for end devices. SATA signature FISes are copied from the unsolicited frame header/buffer when not busy, then transition to final ready. Final substate enters `SCI_PHY_READY`, notifying the controller through link-up callbacks.

Libsas PHY control supports disable, link reset, hard reset through the owning port, and event counter retrieval. Unsupported controls return `-ENOSYS`.

## Dependencies

This file depends on `isci.h`, `host.h`, `phy.h`, SCU event code helpers, OEM/probe-ROM parameter definitions, register field macros, unsolicited-frame control via host helpers, port callbacks, and libsas/ATA structures.

Hardware dependencies include SCU link-layer OOB control bits, SATA spin-up hold, notify enable spin-up, STP RNI mapping, NCQ mapping table clear, PHY capability parity, speed notification event codes, hard-reset event codes, and silicon revision behavior for SSC and timeout programming.

## Integration Points

Host completion routing calls `sci_phy_event_handler` for OSSP, broadcast, and error-counter events, and `sci_phy_frame_handler` for identify/signature-FIS frames. Host power control calls `sci_phy_consume_power_handler`. PHY ready/stopped transitions call back into `sci_controller_link_up` and `sci_controller_link_down`, which then engage port configuration.

`isci_phy_init` prepares the libsas-visible `asd_sas_phy` entries during host allocation. `isci_phy_control` is exported through the libsas domain function template in `init.c`.

## Risks

The PHY state machine is event-order sensitive. The code handles several hardware races by switching between SAS and SATA paths when contradictory events arrive, ignoring duplicate detect events, and restarting on link failure or identify timeout. Missing one event case can leave a PHY stuck in a starting substate.

SATA timers cover both short link-training waits and long signature-FIS waits. Timer callbacks restart training unless canceled, so state exits and deinit must reliably delete timers. Frame storage is protected by `frame_rcvd_lock`, but the active union member depends on protocol and state.

SSC, max link rate, SAS address, and AFE-related programming come from user and OEM parameters. Invalid or unexpected parameter combinations can prevent link training even when the C code builds correctly.

## Test and Build Signals

Build signals include valid register macros, state table indexes matching `enum sci_phy_states`, libsas control prototypes, ATA FIS constants, and frame-copy helpers from host code.

Runtime validation should cover SAS and SATA direct attach, expander identify frames, SATA signature FIS timeout/retry, duplicate and contradictory PHY detect events, link failure recovery, hard reset, broadcast-change deferral until port assignment, event counter reads, suspend/resume protocol-engine handling, and link-rate/protocol reporting to libsas.
