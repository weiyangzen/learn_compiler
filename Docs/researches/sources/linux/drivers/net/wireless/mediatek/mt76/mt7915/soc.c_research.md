# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7915/soc.c

## Purpose
This file implements the MT7981/MT7986 integrated WMAC platform driver glue for the mt7915 family. It powers up and shuts down conninfra/WFSYS, configures A-die variants, maps platform resources, wires interrupts, and registers the normal mt7915 device on SoC systems.

## Important APIs/data structures
The main exported lifecycle functions are `mt7986_wmac_enable()` and `mt7986_wmac_disable()`, used by mt7915 core bring-up/reset paths. The platform driver is `mt798x_wmac_driver`, matching `mediatek,mt7981-wmac` and `mediatek,mt7986-wmac`. Internal helpers include SPI read/write/RMW routines for A-die access, efuse readers, thermal/xtal trim routines for MT7975/MT7976 A-dies, conninfra setup/check functions, WFSYS power sequencing, and platform probe/remove.

Important device fields are `dev->dcm`, `dev->sku`, and `dev->rstc`, mapped or acquired in `mt798x_wmac_init()`. A-die type is represented through `ADIE_SB` and `ADIE_DBDC`, plus chip-id extraction helpers that distinguish 0x7975 and 0x7976 die variants.

## Control flow
Probe maps the primary MMIO resource, calls `mt7915_mmio_probe()`, initializes optional WED IRQ routing, requests the IRQ, maps extra platform resources, resets WFSYS, and calls `mt7915_register_device()`. `mt7986_wmac_enable()` then follows a strict hardware sequence: deassert consys reset, select GPIO pinctrl state, release sleep protection, verify conninfra version, program EMI/sysram bases, discover A-die SKU, configure each present A-die, bring up subsys clocks, wake WFSYS, power firmware microcontroller state, and update SKU decode registers. Disable reverses the sequence by enabling sleep protection, powering WFSYS down, resetting EMI requests, clearing wakeup, asserting sleep protection, and asserting reset.

## Dependencies
The file depends on Linux platform, device-tree, reserved-memory, reset, pinctrl, clock, and polling APIs. It uses `mt7915.h` for device structures and register macros from `regs.h`. It relies on mt76 MMIO helpers, `read_poll_timeout()`, firmware names declared through module firmware metadata, and WED support through `mt7915_mmio_wed_init()`.

## Integration points
This is the platform-bus counterpart to mt7915 PCI/MMIO support. It plugs into the common mt7915 registration path after SoC-specific power and reset are ready. Device-tree reserved memory provides MCU EMI placement, pinctrl states select single-band or DBDC A-die routing, and the reset controller handles the `consys` reset line. Firmware declarations expose MT7981/MT7986 WA/WM/ROM patch names to the kernel firmware loader.

## Risks
Most routines program hardware in timing-sensitive order; misplaced sleeps, poll conditions, or reset states can make the SoC hang during probe or suspend/resume. A-die efuse and trim paths use many magic constants and die-version branches. Some helpers ignore poll return values in clock enable paths, which can hide partial wake failures. The code assumes reserved memory index 0 and platform resource ordering are correct in device tree. SKU/A-die misdetection can select the wrong pinctrl state or trim sequence.

## Test/build signals
Build coverage requires enabling the mt7915 driver with platform/OpenFirmware support. Runtime signals include successful probe for MT7981 and MT7986 compatible nodes, requested IRQ delivery, firmware load, conninfra version polls passing, and clean remove. Hardware testing should validate both single A-die and DBDC boards, reset recovery, firmware boot, and disable/re-enable cycles.
