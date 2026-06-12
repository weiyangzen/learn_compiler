# Research: sources/linux/drivers/platform/mips/ls2k-reset.c

## Purpose
This file installs restart and poweroff callbacks for Loongson-2K1000 systems using the platform power-management register block described by the device tree compatible string `loongson,ls2k-pm`.

## Important APIs/Data Structures
- `ls2k_restart()` writes `0x1` to `RST_CNT` to trigger reset.
- `ls2k_poweroff()` clears PM status and writes sleep-enable plus soft-off bits to `PM1_CNT`.
- `base` stores the ioremapped PM register base.
- `arch_initcall(ls2k_reset_init)` registers the platform hooks early in boot.

## Control Flow
During arch init, `ls2k_reset_init()` finds the first device-tree node matching `loongson,ls2k-pm`, maps resource index zero with `of_iomap()`, and installs `_machine_restart` and `pm_power_off`. Restart and poweroff are direct MMIO writes with no later teardown.

## Dependencies
The code uses Open Firmware address helpers, the generic `pm_power_off` hook, and the MIPS `_machine_restart` hook from `asm/reboot.h`. It requires the PM register range to be present in the device tree.

## Integration Points
The integration points are global machine restart and poweroff callbacks. Once initialized, generic reboot and shutdown paths call this file's callbacks rather than needing a platform device driver.

## Risks
No `iounmap()` or callback rollback is provided, which is typical for arch init hooks but makes failed partial initialization important. If the device-tree compatible or register layout is wrong, reboot or poweroff may silently fail or write to the wrong MMIO address. The poweroff sequence assumes ACPI-style PM status/control semantics for the LS2K block.

## Test/Build Signals
Build coverage requires MIPS reboot symbols and OF address support. Runtime signals are the init log messages on missing node or mapping failure, plus real reboot and poweroff behavior on matching Loongson-2K hardware.
