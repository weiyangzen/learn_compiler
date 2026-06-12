# Research: sources/linux/arch/mips/loongson2ef/common/reset.c

## Purpose
- Installs machine restart, halt, and poweroff callbacks for Loongson 2E/2F platforms.

## Important APIs/Data Structures
- `loongson_reboot()` jumps to `LOONGSON_BOOT_BASE`, optionally using the jump workaround path.
- `mips_reboot_setup()` assigns `_machine_restart`, `_machine_halt`, and `pm_power_off` to Loongson-specific handlers.

## Control Flow
- Restart first calls the board hook `mach_prepare_reboot()`, then jumps to firmware; poweroff calls `mach_prepare_shutdown()` and relies on the generic machine hang path; halt loops in `cpu_wait()`.

## Dependencies
- Uses reboot hooks from `asm/reboot.h` and board-preparation helpers implemented in per-board reset files.

## Integration Points
- Per-board reset helpers in `fuloong-2e/reset.c` and `lemote-2f/reset.c` supply the hardware-specific side effects before firmware takeover.

## Risks
- If firmware entry points or board preparation logic are wrong, restart may hang after devices are partially reset.

## Test/Build Signals
- The practical signal is successful reboot and shutdown on supported boards; the halt path should leave a stable CPU wait loop and console message.
