# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmsmac/aiutils.c

## Purpose
This file implements Broadcom AMBA/AI bus utility support for brcmsmac. It attaches to a bcma bus, records chipcommon/chip/board metadata, initializes clock-control delay policy, exposes chipcommon register access, and checks PCI device removal.

## Important APIs/Data Structures
The implementation uses `struct si_info`/`struct si_pub` from `aiutils.h` and bcma `struct bcma_bus`/`struct bcma_device`. `ai_buscore_setup()` reads chipcommon revision, status, capabilities, and PMU capabilities. Public entry points include `ai_attach()`, `ai_detach()`, `ai_cc_reg()`, `ai_clkctl_init()`, `ai_clkctl_fast_pwrup_delay()`, `ai_clkctl_cc()`, `ai_epa_4313war()`, and `ai_deviceremoved()`.

## Control Flow
`ai_attach()` allocates `si_info` and delegates to `ai_doattach()`. Attach stores bcma and PCI handles, copies chip and board identity from bcma, reads chipcommon state, clears GPIO pull registers, and measures ALP clock when PMU is available. Clock initialization sets the ILP divider, computes PLL/fref delays from slow-clock frequency, and writes chipcommon delay registers. `ai_clkctl_cc()` forwards clock mode changes to `bcma_core_set_clockmode()`. `ai_deviceremoved()` reads the PCI vendor ID to detect surprise removal.

## Dependencies
The file depends on Linux delay support, bcma, PCI config access, Broadcom chipcommon register definitions, PMU helpers, brcm utility allocation macros, and Broadcom hardware IDs.

## Integration Points
brcmsmac hardware initialization uses this layer as a compact chip/bus handle. Other code reads chip capabilities through inline accessors in `aiutils.h`, requests clock policy changes, calculates fast power-up delay for the D11 core, and applies a 4313 external PA workaround.

## Risks
Clock-control values are hardware-sensitive and depend on chipcommon capabilities. `ai_slowclk_src()` currently always returns XTAL, so extending to other clock sources requires revisiting delay math. PCI removal detection is valid only for PCI host type. Attach assumes `pbus->drv_cc.core` is present and that bcma chip/board metadata is initialized.

## Test/Build Signals
Build validates bcma/chipcommon symbol availability. Runtime signals include successful attach on supported PCI/PCIe brcmsmac devices, correct board/chip metadata in debugfs, stable clock-control behavior, and safe handling of surprise PCI removal.
