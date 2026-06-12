# Research: sources/linux/drivers/net/phy/ax88796b_rust.rs

## Purpose

This Rust file is a reference implementation of the Asix AX88772A, AX88772C, and AX88796B PHY driver. It mirrors the C driver behavior through Rust phylib abstractions.

## Important APIs/Data Structures

- `kernel::module_phy_driver!` registers `PhyAX88772A`, `PhyAX88772C`, and `PhyAX88796B` plus a device table.
- Each zero-sized driver struct implements `kernel::net::phy::Driver`.
- `asix_soft_reset()` writes `C22::BMCR` to zero before invoking `genphy_soft_reset()`.
- `BMCR_SPEED100` and `BMCR_FULLDPLX` expose UAPI BMCR bits as Rust constants.
- AX88772A implements custom `read_status`, `suspend`, `resume`, `soft_reset`, and `link_change_notify`.

## Control Flow

The macro generates module and MDIO driver registration. AX88772A status updates link, returns early if down, derives speed and duplex from BMCR, reads LPA, and resolves autonegotiated link mode when autoneg is complete. Its link-change notification reinitializes hardware and restarts autonegotiation on `DeviceState::NoLink`. The other two drivers primarily reuse generic suspend/resume and reset behavior.

## Dependencies

The file depends on the kernel Rust support, Rust phylib abstractions, generated UAPI constants, and `RUST_PHYLIB_ABSTRACTIONS`. Kconfig also requires `AX88796B_PHY` and the Makefile selects this object only when `CONFIG_AX88796B_RUST_PHY` is set.

## Integration Points

It integrates with the same PHY IDs and phylib callbacks as `ax88796b.c`. The Rust module name is `rust_asix_phy`, and device IDs are generated through `DeviceId::new_with_driver`.

## Risks

This driver depends on Rust PHY abstractions matching the C phylib semantics closely. The ignored results in `link_change_notify()` mirror the C driver but can hide restart failures. Any divergence between C and Rust callback behavior undermines the Kconfig claim that features are equivalent.

## Test/Build Signals

Build signal is `CONFIG_AX88796B_RUST_PHY=y` with `CONFIG_AX88796B_PHY` selecting `ax88796b_rust.o`. Runtime signals are the same MDIO matches as the C driver, successful BMCR reset toggling, and AX88772A status behavior matching the C implementation.
