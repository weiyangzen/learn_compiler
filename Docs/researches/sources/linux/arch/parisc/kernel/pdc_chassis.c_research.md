# Research: sources/linux/arch/parisc/kernel/pdc_chassis.c

## Purpose
`pdc_chassis.c` exposes firmware-backed chassis status and warning support on PA-RISC systems. It converts kernel lifecycle events such as boot, panic, reboot, and machine-check-style failures into PDC or PDC_PAT chassis messages, and optionally publishes chassis warning state via procfs.

## Important APIs/Data Structures
The main API is `pdc_chassis_send_status(int message)`, which accepts `PDC_CHASSIS_DIRECT_*` message codes and maps them to either PAT log messages or older display-state writes. Boot-time control is exposed through the `pdcchassis=` kernel parameter and `pdc_chassis_enabled`. The file also defines panic and reboot `notifier_block`s, plus the procfs show/init helpers used when chassis warnings are supported.

## Control Flow
`parisc_pdc_chassis_init` runs during architecture initialization and, if enabled, registers both panic and reboot notifiers after announcing the chassis support flavor. On panic, `pdc_chassis_panic_event` sends a panic status immediately; on reboot, `pdc_chassis_reboot_event` sends shutdown status. `pdc_chassis_send_status` is the core dispatcher: on 64-bit PAT systems it translates generic direct-message enums into `pdc_pat_chassis_send_log` calls with matching log-state pairs, while 32-bit or non-PAT paths use older `pdc_chassis_disp` display codes. If the send succeeds and LCD LED support is enabled, the file requests a front-panel text refresh through `lcd_print(NULL)`. Separately, `pdc_chassis_create_procfs` probes whether firmware warning retrieval is supported and creates `/proc/chassis` when available.

## Dependencies
The file depends on PA-RISC firmware interfaces from `<asm/pdc.h>` and `<asm/pdcpat.h>`, front-panel LED/LCD support, notifier chains for panic and reboot, and optional procfs support. Behavior varies materially with `CONFIG_PDC_CHASSIS`, `CONFIG_PDC_CHASSIS_WARN`, `CONFIG_64BIT`, and `CONFIG_CHASSIS_LCD_LED`.

## Integration Points
This code integrates with firmware event logging, the global kernel panic and reboot paths, and optionally user-visible procfs diagnostics. It also cooperates with the LCD/LED subsystem so chassis-state transitions can update both firmware logs and the front panel. Other PA-RISC error paths can reuse `pdc_chassis_send_status` for HPMC/LPMC reporting.

## Risks
Most risks are platform-compatibility risks. The file contains explicit historical uncertainty around older non-PAT machines, and unsupported firmware combinations simply return `-1`. Notifier callbacks run in sensitive contexts such as panic handling, so firmware calls must remain simple and non-blocking. Warning support is opportunistic: if firmware partially implements the calls, procfs exposure may differ across systems.

## Test/Build Signals
Build signals are the feature guards and successful registration of notifier/procfs hooks. Runtime signals include boot logs announcing chassis support, visible firmware/front-panel state changes across boot, panic, and reboot, and meaningful `/proc/chassis` output on systems that implement warning retrieval. Because this code depends on machine firmware, hardware or emulator coverage is more valuable than unit tests.
