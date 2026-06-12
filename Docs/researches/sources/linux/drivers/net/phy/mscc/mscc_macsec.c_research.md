# Research: sources/linux/drivers/net/phy/mscc/mscc_macsec.c

## Purpose

This file implements MACsec offload support for the Microsemi VSC8584-class PHY family. It programs the PHY's ingress and egress MACsec engines, host/line MAC blocks, flow classifier entries, transform records, default bypass/drop behavior, and packet-number rollover interrupt handling. The public entry points exported to the rest of the MSCC driver are `vsc8584_macsec_init()`, `vsc8584_handle_macsec_interrupt()`, and `vsc8584_config_macsec_intr()`.

## Important APIs and Data Structures

- `vsc8584_macsec_phy_read()` and `vsc8584_macsec_phy_write()` are the low-level 32-bit register accessors. They select `MSCC_PHY_PAGE_MACSEC`, set target bank/address registers, poll command completion, and restore the previous page.
- `struct macsec_flow` is allocated and owned through `priv->macsec_flows`, `priv->ingr_flows`, and `priv->egr_flows`; its fields describe classifier index, bank, SA pointer, match bits, ethertype, priority, destination port, and bypass/drop behavior.
- `vsc8584_macsec_ops` provides the kernel `struct macsec_ops` callbacks for SecY, RXSC, RXSA, and TXSA lifecycle operations.
- `vsc8584_macsec_transformation()` programs transform records with AES-CTR control words, encryption key material, derived GHASH key, next PN/replay window, and SCI.
- `vsc8584_macsec_default_flows()` installs MKA/PAE bypass flows on ingress and egress so key agreement traffic can pass outside protected data traffic.

## Control Flow

Initialization enters through `vsc8584_macsec_init()`, which checks supported PHY IDs, initializes the flow list, installs `phydev->macsec_ops`, and calls `__vsc8584_macsec_init()`. The inner init configures ingress and egress MACsec blocks, host and line MACs, flow-control buffer thresholds, packet queues, and the 1588 processor protocol mode.

When a SecY is added, `vsc8584_macsec_add_secy()` stores `priv->secy`, changes default unmatched behavior according to validation mode, and adds the default MKA bypass flows. RXSA/TXSA additions allocate a free hardware flow, fill match/action fields, program the classifier with `vsc8584_macsec_flow()`, program transform records unless this is an update, and enable the SAM entry if the SA is active. Updates disable the flow before rewriting its classifier fields and then re-enable it. Deleting a SecY or SA disables and frees matching flows.

Runtime open/stop callbacks walk all stored flows and enable or disable their SAM entries. PN rollover interrupt handling reads the egress interrupt status, scans egress transform records, disables the flow whose PN reached `0xffffffff`, and reports wrap through `macsec_pn_wrapped()`.

## Dependencies

The file depends on Linux PHY page/register helpers, the kernel MACsec offload API, the AES helper API, and MSCC-local register definitions from `mscc.h`, `mscc_mac.h`, `mscc_macsec.h`, and `mscc_fc_buffer.h`. It also depends on private state supplied by `struct vsc8531_private`, including `secy`, flow bitmaps, package address, and the list of MACsec flows.

## Integration Points

- Called from `mscc_main.c` through `vsc8584_macsec_init()` during VSC8584-class `config_init`.
- Interrupt enable is coordinated with `vsc85xx_config_intr()` through `vsc8584_config_macsec_intr()`.
- MACsec rollover handling is invoked from the VSC8584 interrupt path through `vsc8584_handle_macsec_interrupt()`.
- PTP integration is indirect: MAC initialization adds MACsec bypass/stall clock configuration when network PHY timestamping is enabled, and `__vsc8584_macsec_init()` updates 1588 processor mode.

## Risks

- Register access polling does not return an error to callers on timeout in the read/write helpers; failed operations may look like ordinary register values.
- `vsc8584_macsec_transformation()` casts key and derived hash bytes to `u32 *`, so byte ordering and alignment assumptions are tied to kernel/architecture behavior and hardware expectations.
- Only 16-byte and 32-byte MACsec keys are accepted; 24-byte AES-192 constants exist in the header but are not accepted here.
- `vsc8584_macsec_find_flow()` matches only association number and bank, so multiple RXSCs with the same association number need careful lifecycle ordering.
- `vsc8584_handle_macsec_interrupt()` assumes `priv->secy` is valid once rollover is indicated.

## Test and Build Signals

Build coverage requires MACsec support and the MSCC PHY driver to compile together with the local headers used here. Runtime validation needs a VSC8584-class PHY and should cover SecY add/delete, RXSA/TXSA add/update/delete, open/stop flow enablement, MKA bypass traffic, strict/check/disabled validation modes, and PN rollover interrupt behavior. Useful negative checks include unsupported key length, flow exhaustion after 16 ingress or egress flows, and SA update with `update_pn` set.
