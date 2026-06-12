# Research: sources/linux/drivers/net/phy/bcm-phy-lib.h

## Purpose

This header declares the shared Broadcom PHY helper API and register-address convenience macros consumed by Broadcom PHY drivers. It is the contract between `bcm-phy-lib.c`, Broadcom family drivers, and optional Broadcom PTP support.

## Important APIs/Data Structures

- `MISC_ADDR()` and 28nm AFE-related macros name register/channel pairs for shared analog setup.
- Expansion, misc, shadow, and RDB access helpers are declared in locked and unlocked forms.
- Shared callbacks and utilities include interrupt handling, APD, EEE, downshift, ethtool stats, RC calibration, 28nm AFE init, jumbo support, and cable-test helpers.
- Optional PTP declarations are guarded by `CONFIG_BCM_NET_PHYPTP`, with no-op inline stubs when unavailable.
- WOL, LED brightness, and LRE configuration helpers are declared for consumers.

## Control Flow

The header itself has no runtime flow. Its conditional PTP block controls whether callers get real function declarations or inline stubs returning neutral values. Inline expansion-register selector helpers add `MII_BCM54XX_EXP_SEL_ER` before calling the exported accessors.

## Dependencies

The header depends on `<linux/brcmphy.h>`, `<linux/phy.h>`, and `<linux/interrupt.h>`. It forward-declares `struct ethtool_wolinfo` to avoid requiring the full ethtool header in every includer.

## Integration Points

Broadcom drivers include this header to call `bcm-phy-lib.c` exported helpers. The header also abstracts optional PTP support so drivers can compile regardless of `CONFIG_BCM_NET_PHYPTP`.

## Risks

The API exposes both `__bcm_*` helpers that assume external MDIO locking and normal helpers that take the lock. Using the wrong variant can race indirect register windows. Conditional PTP stubs must remain semantically safe for callers that do not separately guard PTP operations.

## Test/Build Signals

Build signals include consumers compiling with `CONFIG_BCM_NET_PHYLIB` and both states of `CONFIG_BCM_NET_PHYPTP`. Symbol resolution should find every non-inline declaration in `bcm-phy-lib.o` or the PTP object when selected.
