# Research: sources/linux/drivers/net/ethernet/qualcomm/emac/emac-sgmii.h

## Purpose
This header declares the internal SGMII abstraction used by the Qualcomm EMAC driver. It defines the operation table, per-adapter SGMII state, SoC initializer prototypes, and common lifecycle APIs.

## Important APIs/Data Structures
- `struct sgmii_ops` contains optional `init`, `open`, `close`, `link_change`, and `reset` callbacks.
- `struct emac_sgmii` stores `base`, optional `digital` lane MMIO, IRQ number, consecutive decode-error counter, and selected `sgmii_ops`.
- Public common APIs are `emac_sgmii_config()`, `emac_sgmii_init()`, `emac_sgmii_open()`, `emac_sgmii_close()`, `emac_sgmii_link_change()`, and `emac_sgmii_reset()`.
- SoC initializer prototypes cover `fsm9900`, `qdf2432`, and `qdf2400`.

## Control Flow
The header itself has no executable flow. It establishes the contract used by `emac.c` and `emac-sgmii.c`: probe configures the SGMII state, open/close mirror netdev lifecycle, link changes manage error interrupts, and reset reinitializes the internal PHY.

## Dependencies
It forward-declares `struct emac_adapter` and `struct platform_device`, avoiding direct inclusion cycles with `emac.h`. It depends on Linux type definitions already available through including C files.

## Integration Points
`struct emac_adapter` embeds `struct emac_sgmii` in `emac.h`. Common SGMII code fills this structure, SoC files implement the initializer prototypes, and EMAC netdev lifecycle code calls the declared APIs.

## Risks
The callback table allows NULL operations, so common wrappers must guard every call. The `digital` mapping is optional in the structure but mandatory for QDF24xx initializers. The IRQ is stored as an unsigned integer with zero as the implicit absent value, which makes valid IRQ 0 handling ambiguous.

## Test/Build Signals
Header validation is compile-time: all SGMII implementation files and `emac.c` must agree on prototypes and structure layout. Runtime signal is indirect through successful SGMII probe, open, link-change, and reset paths.
