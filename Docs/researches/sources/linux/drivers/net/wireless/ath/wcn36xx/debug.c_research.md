# Research: sources/linux/drivers/net/wireless/ath/wcn36xx/debug.c

## Purpose
`debug.c` implements optional debugfs controls for the wcn36xx driver, including BMPS power-save toggling, firmware dump command triggering, and firmware feature capability display.

## Important APIs and Data Structures
Public functions under `CONFIG_WCN36XX_DEBUGFS` are `wcn36xx_debugfs_init()` and `wcn36xx_debugfs_exit()`. File operations include `fops_wcn36xx_bmps`, `fops_wcn36xx_dump`, and `fops_wcn36xx_firmware_feat_caps`. It uses `struct wcn36xx`, `struct wcn36xx_vif`, `struct wcn36xx_dfs_entry`, and `struct wcn36xx_dfs_file`.

## Control Flow
Initialization creates a debugfs root under the wiphy debugfs directory and adds `bmps_switcher`, `dump`, and `firmware_feat_caps`. BMPS read scans station VIFs and returns whether the station is in BMPS. BMPS write parses boolean-like first characters and enters or exits BMPS through PMC helpers. Dump write parses up to five integer arguments and sends an SMD dump command. Firmware feature read builds a buffer of supported firmware capability names under `hal_mutex`.

## Dependencies
The file depends on Linux debugfs and uaccess APIs, `wcn36xx.h`, `debug.h`, `pmc.h`, and `firmware.h`. It calls PMC, SMD, firmware capability, and logging helpers outside this file.

## Integration Points
`debug.h` provides stubs when debugfs is disabled. The wcn36xx main driver calls init/exit around device registration. Firmware and power-management subsystems are exposed to developers through these debugfs files.

## Risks
Debugfs writes directly trigger power-state and firmware dump operations, so caller context and device state must be valid. `read_file_bool_bmps()` assumes it can return a value even if no station VIF is found, but `buf[0]` is only assigned inside the matching loop. Firmware capability output truncates at 2048 bytes by design.

## Test and Build Signals
Build with `CONFIG_WCN36XX_DEBUGFS` enabled and disabled. Runtime tests should verify debugfs file creation/removal, BMPS read/write with and without station VIFs, dump argument parsing, firmware capability output under mutex, and no warnings from invalid debugfs dentries.
