# Research: sources/linux/include/linux/usb/phy_companion.h

## Purpose
Declares the companion PHY interface used when the comparator side of a USB PHY is represented separately.

## Important APIs/Data Structures
`struct phy_companion` has two callbacks: `set_vbus(struct phy_companion *x, bool enabled)` for A-peripheral VBUS control and `start_srp(struct phy_companion *x)` for B-device session request protocol.

## Control Flow
USB OTG/PHY code holding a companion object calls `set_vbus` when it needs comparator-side VBUS control and `start_srp` when a B-device needs to request a session from an A-host.

## Dependencies
Includes `linux/usb/otg.h` and depends on OTG/PHY code that owns and wires a `struct phy_companion` instance.

## Integration Points
Integrates split PHY designs where comparator responsibilities for VBUS, ID, and SRP are outside the primary USB PHY object.

## Risks
Companion lifetime must match the primary PHY user. Callers must handle missing callbacks. Incorrect association can route VBUS or SRP requests to the wrong comparator hardware.

## Test/Build Signals
Signals include successful callback invocation for VBUS and SRP paths, OTG role/session behavior on hardware with a comparator companion, and remove-order handling by the owning PHY code.
