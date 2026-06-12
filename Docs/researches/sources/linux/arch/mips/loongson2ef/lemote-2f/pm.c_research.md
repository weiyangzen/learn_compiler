# Research: sources/linux/arch/mips/loongson2ef/lemote-2f/pm.c

## Purpose
- Adds Lemote 2F-family wake-source programming and wake-event filtering on top of the common Loongson 2EF suspend core.

## Important APIs/Data Structures
- `setup_wakeup_events()` enables keyboard and SCI wake sources on Mengloong and Yeeloong machines using PIC masks and `i8042_enable_kbd_port()`.
- `wakeup_loongson()` classifies the wake IRQ, queries EC SCI events, and schedules `yeeloong_lid_update_task` after lid-open wakeups.
- `mach_suspend()` and `mach_resume()` weakly disable and re-enable the CS5536 MFGPT0 counter around suspend.

## Control Flow
- Suspend-time setup arms keyboard and lid wakeup; resume-time filtering only accepts keyboard IRQ1 or SCI `EVENT_LID` combined with an open-lid EC state.

## Dependencies
- Depends on the EC helper APIs, `mach_i8259_irq()` from the board IRQ file, i8042 controller commands, and the common suspend loop in `common/pm.c`.

## Integration Points
- This file is the board-specific implementation of the weak hooks declared in the common PM layer, and it exports the lid-report callback symbol for higher-level laptop support.

## Risks
- Wake logic is narrow by design, so any EC protocol change can prevent resume; scheduling delayed work from a wake path is also easy to regress if suspend timing changes.

## Test/Build Signals
- Key validation is reliable suspend/resume on Yeeloong or Mengloong hardware from both keyboard and lid-open events.
