# Research: sources/linux/arch/mips/Kconfig.debug

## Purpose
This file groups MIPS-specific debug and early-boot diagnostics options. It mainly controls early serial output, built-in command-line policy, compressed-kernel debug support, and a few architecture-specific debugfs/testing toggles.

## Important APIs/Data Structures
Important symbols are `EARLY_PRINTK`, `EARLY_PRINTK_8250`, `CMDLINE_BOOL`, `CMDLINE`, `CMDLINE_OVERRIDE`, `DEBUG_ZBOOT`, `ZBOOT_INGENIC_UART`, `SPINLOCK_TEST`, `SCACHE_DEBUGFS`, and the `MIPS_CPS_NS16550_BOOL` submenu with its base, shift, and width settings.

## Control Flow
The file layers optional debug features behind capability symbols. `EARLY_PRINTK` only appears when `SYS_HAS_EARLY_PRINTK` is selected elsewhere. `EARLY_PRINTK_8250` depends on both early printk and `USE_GENERIC_EARLY_PRINTK_8250`. The built-in command-line block is only active when `CMDLINE_BOOL` is enabled. The CPS secondary-core UART options are wrapped in `if MIPS_CPS_NS16550_BOOL`, so the base address and access-width settings are only configurable once that parent switch is on.

## Dependencies
It depends on core architecture symbols supplied by `arch/mips/Kconfig`, especially `SYS_HAS_EARLY_PRINTK`, `SYS_SUPPORTS_ZBOOT`, `MIPS_CPS`, and `DEBUG_FS`.

## Integration Points
The selected symbols influence early console code, compressed-kernel debugging, and boot argument composition. They also affect build flags indirectly because some debug modes increase image size or enable extra code paths.

## Risks
These options are operationally invasive. `CMDLINE_OVERRIDE` can hide bootloader-provided arguments, `DEBUG_ZBOOT` changes compressed-kernel behavior and image size, and early printk can mask timing-sensitive bugs or confuse userspace-facing console expectations.

## Test/Build Signals
Successful use is visible very early in boot logs. `EARLY_PRINTK_8250` and `MIPS_CPS_NS16550` are especially easy to validate because they affect pre-console output. `SPINLOCK_TEST` and `SCACHE_DEBUGFS` surface through debugfs rather than compile-time logs.
