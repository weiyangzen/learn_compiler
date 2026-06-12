# Research: sources/linux/drivers/net/can/ifi_canfd/Kconfig

## Purpose
This Kconfig fragment declares the build option for the IFI CAN FD platform-bus driver. It lets kernel configuration select the driver as built-in, module, or disabled for systems containing the I/F/I CAN_FD soft IP block.

## Important APIs/Data Structures
- `config CAN_IFI_CANFD` is the only symbol defined by this file.
- `depends on HAS_IOMEM` expresses that the driver requires MMIO access support.
- `tristate "IFI CAN_FD IP"` permits `y`, `m`, or `n`.
- The help text documents that the IP is usually synthesized into FPGA or CPLD logic and attached through the Linux platform bus abstraction.

## Control Flow
Kconfig has declarative control flow. When `HAS_IOMEM` is available, users or defconfigs can enable `CAN_IFI_CANFD`. The selected value is later consumed by the directory Makefile to decide whether `ifi_canfd.o` is linked into the kernel image or built as a module.

## Dependencies
- Depends on the broader CAN network driver Kconfig hierarchy to source this fragment.
- Requires `HAS_IOMEM` because `ifi_canfd.c` uses `devm_platform_ioremap_resource()`, `readl()`, and `writel()` against controller registers.
- The option implicitly depends on SocketCAN core infrastructure through the object it enables, although this file only states the MMIO dependency.

## Integration Points
- `sources/linux/drivers/net/can/ifi_canfd/Makefile` maps `CONFIG_CAN_IFI_CANFD` to `ifi_canfd.o`.
- Device trees with compatible `ifi,canfd-1.0` can bind to the platform driver only when this symbol is enabled.
- Kernel build systems, defconfigs, and distribution configs use this symbol to include or omit the driver.

## Risks
- If higher-level CAN dependencies are not enforced by the surrounding Kconfig menu, the driver could be configured without required CAN core symbols; this file itself only declares `HAS_IOMEM`.
- The help text is the main user-facing description, so inaccurate wording can mislead users about platform-bus versus PCI/USB device support.

## Test/Build Signals
- `CONFIG_CAN_IFI_CANFD=m` should produce an `ifi_canfd.ko` module through the local Makefile.
- `CONFIG_CAN_IFI_CANFD=y` should link the driver into the kernel when the parent CAN driver directory is built.
- Kconfig visibility should disappear on architectures without `HAS_IOMEM`.
