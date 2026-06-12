# Research: sources/linux/drivers/pmdomain/mediatek/Makefile

## Purpose
This Makefile maps MediaTek/Airoha PM-domain Kconfig symbols to object files and applies a targeted compiler-flag removal for one SMCCC-using object under a specific ARM Thumb2/Clang configuration.

## Important APIs/Data Structures
The build mappings are `CONFIG_MTK_MFG_PM_DOMAIN -> mtk-mfg-pmdomain.o`, `CONFIG_MTK_SCPSYS -> mtk-scpsys.o`, `CONFIG_MTK_SCPSYS_PM_DOMAINS -> mtk-pm-domains.o`, and `CONFIG_AIROHA_CPU_PM_DOMAIN -> airoha-cpu-pmdomain.o`. `CFLAGS_REMOVE_airoha-cpu-pmdomain.o` is the special build variable.

## Control Flow
Kbuild evaluates the `obj-$(CONFIG_...)` lines and compiles linked-in or modular objects according to the symbols. If both `CONFIG_THUMB2_KERNEL` and `CONFIG_CC_IS_CLANG` are `y`, it removes `$(CC_FLAGS_FTRACE)` from the Airoha object to avoid register conflicts around SMCCC calls.

## Dependencies
The file depends on Kconfig symbols defined in the sibling `Kconfig` and on Kbuild support for per-object `CFLAGS_REMOVE_*`. The ftrace removal depends on the kernel's `CC_FLAGS_FTRACE` variable.

## Integration Points
This is the only build connection between the MediaTek PM-domain menu and the C drivers in this subset. The Airoha workaround integrates with ARM calling-convention constraints by keeping Clang's Thumb2 frame-pointer/profiling instrumentation away from SMCCC code.

## Risks
A symbol/object mismatch silently drops driver coverage. The Airoha workaround is conditional; if the SMCCC register conflict appears under another instrumentation mode, this Makefile would need adjustment. The extra spacing before some `+=` operators is cosmetic but worth preserving to avoid unrelated churn.

## Test/Build Signals
Build signals are the expected object files appearing in verbose Kbuild output for enabled symbols and `airoha-cpu-pmdomain.o` compiling cleanly with Thumb2, Clang, and tracing/profiling enabled.
