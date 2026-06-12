# Research: sources/linux/drivers/reset/reset-brcmstb-rescal.c

## Purpose
This file implements the Broadcom STB RESCAL reset controller for SATA/PCIe rescalibration logic.

## Important APIs/data structures
`struct brcm_rescal_reset` stores the MMIO base and reset-controller device. Register constants define start, control, and status offsets. `brcm_rescal_reset_ops` implements `.reset` and custom OF translation.

## Control flow
Probe maps the MMIO resource, exposes one reset, installs `brcm_rescal_reset_xlate()`, and registers the provider. Reset sets the start bit, polls the status bit until complete, then clears start.

## Dependencies
The driver depends on platform bus, OF matching, MMIO, polling helpers, and reset-controller APIs.

## Integration points
The OF compatible is `brcm,bcm7216-pcie-sata-rescal`. Kconfig `RESET_BRCMSTB_RESCAL` covers Broadcom STB and BCM2835-style builds.

## Risks
Polling timeout or hardware status failures directly fail reset requests. The xlate function accepts only reset ID zero, reflecting the single reset line.

## Test/build signals
Built by `CONFIG_RESET_BRCMSTB_RESCAL`. Runtime success requires a mapped RESCAL register block and status polling completion.
