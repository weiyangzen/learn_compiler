# Research: sources/linux/drivers/net/ethernet/wangxun/txgbe/txgbe_phy.h

## Purpose
This header publishes the TXGBE PHY/link lifecycle API used by the rest of the TXGBE physical-function driver.

## important APIs/data structures
- `txgbe_link_irq_handler(int irq, void *data)` handles link-related miscellaneous IRQs.
- `txgbe_init_phy(struct txgbe *txgbe)` initializes phylink, external PHY, XPCS, SFP, GPIO, I2C, and clock resources as appropriate.
- `txgbe_remove_phy(struct txgbe *txgbe)` tears down the resources initialized by `txgbe_init_phy()`.
- The header relies on `struct txgbe` being defined by `txgbe_type.h` before use.

## control flow
There is no executable control flow in this header. It forms the call boundary between TXGBE core probe/remove or IRQ code and the implementation in `txgbe_phy.c`.

## Dependencies
- Local `struct txgbe` and TXGBE register/type definitions from `txgbe_type.h`.
- Linux IRQ type definitions must be available before the prototype is compiled.

## integration points
- Included by TXGBE source files that need to initialize link hardware or register link IRQ handling.
- Keeps the PHY implementation private while exposing only lifecycle and IRQ entry points.

## Risks
- Because this header does not include `txgbe_type.h` or IRQ headers itself, include order matters in consumers.
- Any signature change affects TXGBE probe/remove and IRQ registration paths.

## test/build signals
- Compile success confirms consumers provide `struct txgbe` and `irqreturn_t` declarations before including this header.
- No direct runtime tests exist for the header; behavior is covered through `txgbe_phy.c` initialization and IRQ paths.
