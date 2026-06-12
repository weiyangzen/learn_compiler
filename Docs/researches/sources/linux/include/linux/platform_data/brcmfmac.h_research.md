# Research: sources/linux/include/linux/platform_data/brcmfmac.h

## Purpose
Defines platform data for Broadcom brcmfmac Wi-Fi devices, covering power hooks, firmware path override, country-code translation, device matching, and SDIO-specific tuning.

## Important APIs/Data Structures
`enum brcmf_bus_type` identifies SDIO, USB, and PCIE. `struct brcmfmac_sdio_pd` stores SDIO txglom size, drive strength, OOB IRQ data, scatterlist alignment quirks, and reset hook. `struct brcmfmac_pd_cc_entry` and `struct brcmfmac_pd_cc` translate ISO country codes to firmware codes/revisions. `struct brcmfmac_pd_device` matches id/rev/bus type and stores feature disable masks plus bus-specific data. `struct brcmfmac_platform_data` stores power hooks, alternative firmware path, device count, and flexible device array.

## Control Flow
Platform code must register data early enough for brcmfmac init. On load/unload, the driver can call `power_on` and `power_off`, match detected devices against the table, apply feature disables, country-code mapping, firmware path, and SDIO options.

## Dependencies
No explicit includes are present; uses `bool`, fixed-width integer aliases, and flexible arrays.

## Integration Points
Integrates brcmfmac with platform power control, firmware loading, regulatory country mapping, SDIO host quirks, OOB IRQs, and device-specific feature overrides.

## Risks
Built-in platform data must initialize before brcmfmac device init or it may be silently ignored. Flexible-array `device_count`/table sizing must be correct. OOB IRQ flags, alignment quirks, and reset hooks are board-specific and can destabilize SDIO communication if wrong.

## Test/Build Signals
Build brcmfmac as module and built-in if used. Runtime checks should cover platform-data detection, power sequencing, firmware path selection, country-code mapping, SDIO data transfer, OOB interrupts, and reset recovery.
