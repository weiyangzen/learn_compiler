# Research: sources/linux/drivers/net/phy/mscc/mscc.h

## Purpose

This header is the shared internal contract for the Microsemi/Microchip VSC85xx PHY driver family. It defines register constants, page numbers, PHY IDs, firmware names, private state, shared package state, CSR/MCB helper prototypes, and optional MACsec/PTP interfaces.

## Important APIs/Data Structures

- Register macros cover standard, extended, GPIO, 1588, test, token-ring, SERDES, WOL, LED, firmware, processor-command, and CSR/MCB access paths.
- PHY ID macros identify VSC8501/8502/8504/8514/8530/8531/8540/8541/8552/856x/8572/8574/8575/8582/8584 and the vendor mask.
- `struct vsc8531_private` holds per-PHY runtime state: LED modes, statistics, package address data, optional MACsec state, `struct mii_timestamper`, PTP state, timestamp locks, GPIO, and RX skb queues.
- `struct vsc85xx_shared_private` stores package-shared GPIO locking.
- Exported internal prototypes include CSR access, base PHY access, S6G MCB update/commit, processor command execution, optional MACsec hooks, and optional PTP hooks.

## Control Flow

The header does not execute logic, but it shapes control flow in the MSCC driver. Main and SERDES code use the register/page macros to select PHY pages, issue processor commands, access CSRs, configure SERDES MCB state, and manipulate per-PHY/package state. Conditional sections either declare MACsec/PTP functions supplied by optional objects or provide no-op/stub implementations when those features are disabled.

## Dependencies

It depends on common kernel bit macros, phylib structures, optional MACsec definitions from `mscc_macsec.h`, timestamping structures such as `struct mii_timestamper`, GPIO descriptors, sk_buff queues, and kernel configuration symbols for MACsec, OF MDIO, and network PHY timestamping.

## Integration Points

`mscc_main.c`, `mscc_serdes.c`, `mscc_macsec.c`, and `mscc_ptp.c` share this header. The Makefile's optional object selection aligns with the header's stubs, allowing the main driver to call PTP and MACsec hooks while still building when the features are disabled. The firmware filename macros integrate with request-firmware paths for VSC8584/VSC8574 Rev.B internal 8051 firmware.

## Risks

Many macros encode page-specific or target-specific register numbers; using one on the wrong page can affect unrelated hardware. `struct vsc8531_private` combines link, LED, statistics, MACsec, and PTP state, so lifetime and initialization ordering are important. The optional stubs return success or `IRQ_NONE`, which is correct for disabled features but can hide missing configuration if a caller expects hardware support. Shared package fields such as base addresses and GPIO locks must be consistent across multi-port PHYs.

## Test/Build Signals

Build signals include successful compilation of MSCC objects with MACsec/PTP enabled and disabled. Runtime signals include correct PHY ID matching, page switching, statistics collection, LED setup, firmware loading for affected revisions, SERDES initialization through MCB helpers, and optional MACsec/PTP operations only appearing when the corresponding configs are enabled.
