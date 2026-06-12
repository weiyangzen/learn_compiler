# Research: sources/linux/drivers/watchdog/Kconfig

## Purpose
This Kconfig file defines the watchdog subsystem configuration menu, core framework options, pretimeout governor options, and the build-time selection surface for watchdog drivers across architectures and buses.

## Important APIs/Data Structures
The central symbols are `WATCHDOG`, `WATCHDOG_CORE`, `WATCHDOG_NOWAYOUT`, `WATCHDOG_HANDLE_BOOT_ENABLED`, `WATCHDOG_OPEN_TIMEOUT`, `WATCHDOG_SYSFS`, `WATCHDOG_HRTIMER_PRETIMEOUT`, and the `WATCHDOG_PRETIMEOUT_GOV*` family. For this work item, relevant driver symbols include `AIROHA_WATCHDOG`, `ARMADA_37XX_WATCHDOG`, `ASM9260_WATCHDOG`, `AT91RM9200_WATCHDOG`, `AT91SAM9X_WATCHDOG`, `ARM_SMC_WATCHDOG`, `ASPEED_WATCHDOG`, `APPLE_WATCHDOG`, `ACQUIRE_WDT`, `ADVANTECH_WDT`, `ADVANTECH_EC_WDT`, `ALIM1535_WDT`, `ALIM7101_WDT`, `ATH79_WDT`, `BCM47XX_WDT`, `BCM2835_WDT`, `BCM_KONA_WDT`, `BCM_KONA_WDT_DEBUG`, and `BCM7038_WDT`.

## Control Flow
Kconfig evaluation first gates the entire file under `if WATCHDOG`. It then exposes core framework options, optional pretimeout governor selection, and per-driver tristate/bool symbols with architecture, bus, OF, PCI, I/O-port, clock, and syscon dependencies. Driver symbols that use the watchdog core usually `select WATCHDOG_CORE`; older miscdevice drivers may not.

## Dependencies
Dependencies include architecture symbols such as `X86`, `ARCH_AIROHA`, `ARCH_MVEBU`, `ARCH_ASPEED`, `ARCH_APPLE`, `ARCH_BCM2835`, `ARCH_BCM_MOBILE`, `ATH79`, `BCM47XX`, and `ARCH_BRCMSTB`; infrastructure symbols such as `OF`, `PCI`, `HAS_IOMEM`, `HAS_IOPORT`, `MFD_SYSCON`, `ISA_BUS_API`, `HAVE_ARM_SMCCC`, and `WATCHDOG_CORE`; and optional debug support through `BCM_KONA_WDT_DEBUG`.

## Integration Points
Each symbol is consumed by `drivers/watchdog/Makefile` to include an object file. The global options feed shared watchdog framework behavior such as nowayout default policy, boot-enabled watchdog handling, open timeout, sysfs attributes, and pretimeout behavior.

## Risks
Incorrect dependencies can expose a driver where required APIs are missing or hide valid compile-test coverage. Drivers that do not select `WATCHDOG_CORE` are legacy miscdevice implementations, so users should not assume all enabled watchdogs use `struct watchdog_device`. Global options such as `WATCHDOG_NOWAYOUT` and boot-enabled watchdog handling materially affect runtime semantics.

## Test/Build Signals
Build signals include all listed driver symbols selecting or depending on the infrastructure their source uses, and `make oldconfig`/`allyesconfig` preserving valid dependency resolution. Runtime signals are indirect: selecting each symbol should build the matching object from the Makefile, and global options should be visible in module parameters or watchdog core behavior where drivers use them.
