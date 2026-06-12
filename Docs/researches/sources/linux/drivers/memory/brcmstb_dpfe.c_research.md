# Research: sources/linux/drivers/memory/brcmstb_dpfe.c

## Purpose
This file implements the Broadcom STB DDR PHY Front End driver. It loads or validates DCPU firmware, communicates with the DCPU through mailbox/message RAM registers, and exposes DRAM information such as firmware version, refresh data, vendor mode registers, or API v3 DRAM data through sysfs.

## Important APIs/Data Structures
Important structures are `struct dpfe_firmware_header` for firmware image layout, `struct init_data` for parsed firmware metadata, `struct dpfe_api` for per-firmware API version, sysfs attribute group, firmware name, and command templates, and `struct brcmstb_dpfe_priv` for MMIO bases, device pointer, API selection, and the command mutex. Command fields are indexed by `enum dpfe_msg_fields`; public sysfs attributes are `dpfe_info`, `dpfe_refresh`, `dpfe_vendor`, and `dpfe_dram` depending on API version.

## Control Flow
Probe maps `dpfe-cpu`, `dpfe-dmem`, and `dpfe-imem` resources, selects API data from OF match data, downloads firmware if needed, and creates the API-specific sysfs groups. Firmware download first tries an already-running DCPU by sending GET_INFO. If firmware must be loaded, it requests the API firmware name, verifies magic, size, endian format, and checksum placement, disables the DCPU, writes DMEM and IMEM words with endian conversion, verifies checksum by reading memory back, then enables the DCPU. Command sending waits for host mailbox readiness, writes a command plus checksum to message RAM, signals the DCPU, waits for a response, copies response words, finalizes the mailbox according to API version, verifies response checksum, and maps firmware error bits to negative codes.

## Dependencies
The driver depends on platform MMIO resource mapping, firmware loading, OF match data, sysfs attribute groups, mutexes, delays, relaxed MMIO accessors, and module platform-driver registration. It is built by `CONFIG_BRCMSTB_DPFE`.

## Integration Points
Device tree compatible strings select legacy old-v2, new-v2, or v3 API behavior. API v2 exposes info, refresh, and vendor sysfs files; API v3 exposes info and consolidated DRAM data. Firmware may be provided externally for the old API or preloaded by boot firmware for newer APIs.

## Risks
Mailbox communication has bounded polling with millisecond sleeps; firmware hangs surface as timeout errors. API v2 response pointers can refer to message RAM or DMEM and invalid message types are treated as critical communication errors. Firmware layout handling supports both endian formats, but size/checksum validation must remain synchronized with the firmware format. `store_refresh()` writes a user value directly to the firmware-provided refresh interval location, so incorrect firmware response pointers would be dangerous. New API command arrays must provide valid checksum argument counts.

## Test/Build Signals
Build should cover `CONFIG_BRCMSTB_DPFE` as module and built-in. Runtime signals include successful resource mapping, API version log message, firmware request/defer behavior, checksum failure rejection, sysfs file presence matching compatible/API version, successful GET_INFO formatting, refresh/vendor/DRAM reads, refresh writes for API v2, timeout handling, and resume re-download or validation.
