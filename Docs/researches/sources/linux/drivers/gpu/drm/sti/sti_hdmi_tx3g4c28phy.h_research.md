# Research: sources/linux/drivers/gpu/drm/sti/sti_hdmi_tx3g4c28phy.h

## Purpose
`sti_hdmi_tx3g4c28phy.h` declares the TX3G4C28 HDMI PHY operations object for the main HDMI driver.

## Important APIs/Data Structures
The only symbol is `extern struct hdmi_phy_ops tx3g4c28phy_ops`, with the type imported from `sti_hdmi.h`.

## Control Flow
The header has no executable flow. It allows `sti_hdmi.c` to reference the PHY operations in its OF match table.

## Dependencies
It depends directly on `sti_hdmi.h` for `struct hdmi_phy_ops` and `struct sti_hdmi` declarations used by the implementation.

## Integration Points
`sti_hdmi.c` stores `&tx3g4c28phy_ops` as match data for `"st,stih407-hdmi"` and invokes the ops during bridge enable/disable.

## Risks
Only one PHY ops object is declared here, so adding another compatible PHY needs either another header declaration or a different registration pattern.

## Test/Build Signals
Compile signals are successful linkage of `tx3g4c28phy_ops` between HDMI core and PHY object. Runtime validation is HDMI OF match data resolving to non-null start/stop callbacks.
