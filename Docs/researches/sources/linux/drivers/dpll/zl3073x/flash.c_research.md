# Research: sources/linux/drivers/dpll/zl3073x/flash.c

## Purpose
This file implements low-level firmware flashing primitives for ZL3073x devices while they are in flash-utility mode. It handles utility download, flash command submission, block slicing, page copy, mode entry, and mode exit.

## Important APIs/Data Structures
Exported functions are `zl3073x_flash_mode_enter()`, `zl3073x_flash_mode_leave()`, `zl3073x_flash_page()`, `zl3073x_flash_page_copy()`, and `zl3073x_flash_sectors()`. Internally it uses helpers such as `zl3073x_flash_download()`, `zl3073x_flash_wait_ready()`, `zl3073x_flash_cmd_wait()`, `zl3073x_flash_get_sector_size()`, and `zl3073x_flash_block()`. Flash progress and failures are surfaced through extack plus `zl3073x_devlink_flash_notify()`.

## Control Flow
Flash mode entry writes a predefined pre-sequence to raw HW registers, downloads the utility image into device memory, writes a post-sequence, verifies the utility identity, and enables host control. Flashing then proceeds by downloading data blocks, programming image metadata registers, issuing the chosen flash command, waiting for completion, and checking utility error registers. Flash mode exit sets a reset flag, performs a CPU-reset sequence, waits for reboot, and verifies that reset status clears.

## Dependencies
This file depends on raw and typed register helpers from `core.c`, devlink status reporting from `devlink.h`, and register/bit definitions in `regs.h`. It is driven by `devlink.c` and `fw.c`.

## Integration Points
`fw.c` chooses which flash primitive to call for each parsed firmware component. `devlink.c` brackets these calls with runtime stop/start and devlink flash-update callbacks.

## Risks
The main risks are interruption and recovery: a failed flash command, utility verification failure, or interrupted block download can leave the device mid-update. Timeouts, raw HWREG sequences, and utility-specific magic values make this path sensitive to hardware revisions and sequencing errors. There is also a small implementation issue in `zl3073x_write_hwreg_seq()` upstream of this file that can affect intended per-step waits.

## Test/Build Signals
Build signals are link-time only; the real confidence comes from devlink flash-update behavior, extack error quality, progress notifications, and successful return to normal mode after flashing.
