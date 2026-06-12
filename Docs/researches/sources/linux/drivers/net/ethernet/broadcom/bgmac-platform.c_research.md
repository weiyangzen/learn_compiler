# Research: sources/linux/drivers/net/ethernet/broadcom/bgmac-platform.c

## Purpose
This file is the platform-device front-end for Broadcom iProc/AMAC GMAC hardware. It maps platform MMIO resources, configures optional IDM and NICPM blocks, connects a PHY from device tree or fixed-link fallback, installs platform-specific `struct bgmac` callbacks, and delegates common Ethernet behavior to `bgmac.c`.

## Important APIs/Data Structures
- `bgmac_probe()` allocates and initializes a platform `struct bgmac`.
- `bgmac_remove()` delegates teardown to `bgmac_enet_remove()`.
- `bgmac_suspend()` and `bgmac_resume()` call common suspend/resume helpers when power management is enabled.
- Platform callback functions implement register access, IDM access, clock enable/status, and unsupported BCMA-only chipcommon/common-core hooks.
- `bgmac_nicpm_speed_set()` programs NICPM pad and IOMUX speed settings before invoking common link adjustment.

## Control Flow
The platform driver matches OF compatibles, allocates the common object, sets 4707-family-style feature flags, reads the MAC address, obtains the IRQ, maps `amac_base`, optionally maps `idm_base` and `nicpm_base`, installs callbacks, selects a PHY connection strategy from the presence of `phy-handle`, and calls `bgmac_enet_probe()`. On link changes with NICPM present, speed-specific IOMUX settings are written before `bgmac_adjust_link()` updates the MAC. Suspend and resume call into the common driver.

## Dependencies
- Depends on platform device, OF address/network/MDIO helpers, phylib, BCMA register constants used by shared hardware blocks, and `bgmac.h`.
- Depends on `bgmac.c` for allocation, netdevice registration, fixed PHY connection, link adjustment, and common PM routines.

## Integration Points
- Binds to OF compatibles `brcm,amac`, `brcm,nsp-amac`, and `brcm,ns2-amac`.
- Provides the common driver with platform MMIO accessors and optional IDM-backed clock control.
- Integrates device-tree PHY handles with phylib, or forces a fixed 2.5G-capable path when no PHY handle is present.
- Optional NICPM resources integrate board-level RGMII pad and speed programming into link-change handling.

## Risks
- Several callbacks warn if reached because they represent BCMA-only operations; feature flags must prevent common code from calling them on unsupported platforms.
- Optional `idm_base` changes `BGMAC_FEAT_IDM_MASK` behavior, so a missing or malformed resource can alter reset and DMA capability checks.
- Missing `phy-handle` forces direct fixed PHY behavior and sets forced 2.5G speed, which may be wrong for boards that omitted DT data accidentally.
- NICPM speed programming supports only 10/100/1000 values and defaults unsupported speeds to 1000M.

## Test/Build Signals
- Build coverage requires platform, OF, phylib, and common BGMAC support.
- Runtime validation includes successful resource mapping by name, IRQ acquisition, PHY connection, link speed changes with NICPM present, suspend/resume, and traffic through the common RX/TX path.
