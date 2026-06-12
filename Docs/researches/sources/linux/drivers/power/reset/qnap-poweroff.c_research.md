# Research: sources/linux/drivers/power/reset/qnap-poweroff.c

## Purpose
Implements QNAP/Synology Orion-style NAS poweroff signaling through UART registers and clock-derived timing.

## Important APIs/Data Structures
`struct power_off_cfg` describes board-specific UART character/control behavior. Globals include mapped `base`, `tclk`, and selected `cfg`. Important functions are `qnap_power_off`, `qnap_power_off_probe`, and remove.

## Control Flow
Probe matches board config, maps the UART/control resource, obtains the clock rate, and installs `pm_power_off`. The poweroff function writes a configured character or UART sequence to notify the board microcontroller to cut power.

## Dependencies
Depends on Orion platform support, OF matching, MMIO, clocks, serial register definitions, and global `pm_power_off`.

## Integration Points
Selected by `POWER_RESET_QNAP`; it integrates NAS enclosure management hardware with Linux shutdown using the UART side channel expected by the board.

## Risks
Global state and `pm_power_off` ownership allow only one active instance. UART timing and character values are board-specific. If the management controller is absent or not listening, poweroff fails.

## Test/Build Signals
Build with `PLAT_ORION`. Runtime tests should verify compatible-specific config, clock acquisition, UART register waveform, and hook cleanup on remove.
