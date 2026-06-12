# Research: sources/linux/drivers/net/wireless/broadcom/b43/phy_ac.h

## Purpose

`phy_ac.h` declares AC-PHY register constants, an AC private-state structure, and the exported AC PHY operation table. It is the local contract between AC PHY code and the common b43 PHY dispatcher.

## Important APIs/Data Structures

- Includes `phy_common.h`, giving access to `struct b43_phy_operations` and common PHY types.
- AC baseband/control registers include `B43_PHY_AC_BBCFG`, `B43_PHY_AC_BANDCTL`, table ID/offset/data registers, classifier control, bandwidth registers, RF control command, and per-core clip registers.
- Important masks include `B43_PHY_AC_BBCFG_RSTCCA`, `B43_PHY_AC_BANDCTL_5GHZ`, classifier enables for CCK/OFDM/waited operation, and clip disable bits for cores 1 through 3.
- `struct b43_phy_ac` is currently empty, acting as a placeholder for AC-specific state.
- `extern const struct b43_phy_operations b43_phyops_ac;` exposes the AC operation table implemented in `phy_ac.c`.

## Control Flow

The header has no executable control flow. Common code chooses `b43_phyops_ac` based on PHY type, then AC code may use these register constants to program AC baseband/radio state. The empty private state is allocated/freed by `phy_ac.c` even though no fields are currently stored.

## Dependencies

- Depends on `phy_common.h` for the operation-table type and common PHY declarations.
- Register constants depend on b43 AC hardware MMIO/PHY register layout.
- The operation table is defined in `phy_ac.c`; enabling AC PHY without that object would fail to link.

## Integration Points

- Used by `phy_common.c` for AC operation selection and by `phy_ac.c` for its private state and register definitions.
- AC register constants line up with `main.c` AC support for core revisions 40/42 and radio ID 0x2069.
- The table register constants are intended for future or external AC table programming through PHY register access helpers.

## Risks

- `struct b43_phy_ac` being empty signals that AC support is skeletal; future fields must account for allocation, initialization, reset, and cleanup ordering.
- Constants are raw AC PHY offsets, unlike A-PHY routed macros; callers must use the correct common access path for AC.
- No helper functions wrap the AC table register triplet, so future code may duplicate sequencing unless an abstraction is added.

## Test/Build Signals

- Build with `CONFIG_B43_PHY_AC` validates the declaration/definition link between `phy_ac.h` and `phy_ac.c`.
- Runtime validation is AC hardware-specific: successful PHY allocation and absence of null operation callbacks are the first signals, followed by correct radio register reads and default channel behavior.
