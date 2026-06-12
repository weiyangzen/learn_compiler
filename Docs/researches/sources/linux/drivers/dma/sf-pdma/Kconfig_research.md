# Research: sources/linux/drivers/dma/sf-pdma/Kconfig

## Purpose
This Kconfig entry gates build-time enablement of the SiFive Platform DMA driver. It defines the user-visible symbol that turns on the controller implementation in `sf-pdma.c`.

## Important APIs/Data Structures
- `config SF_PDMA` is the only exported configuration symbol in this file.
- The symbol is `tristate`, so the driver can be built-in, modular, or disabled.
- It `select`s `DMA_ENGINE` and `DMA_VIRTUAL_CHANNELS`, which are the core kernel frameworks the implementation depends on.

## Control Flow
- During kernel configuration, selecting `SF_PDMA` pulls in the DMAengine core and virtual-channel helper support automatically.
- The matching `Makefile` uses `CONFIG_SF_PDMA` to compile `sf-pdma.o`.
- At runtime this config has no direct code path; its effect is purely whether the platform driver is built and linked.

## Dependencies
- Depends on `HAS_IOMEM`, reflecting the driver's need for MMIO register access.
- Indirectly depends on the platform device, OF DMA, and DMAengine infrastructure implemented in the source file.

## Integration Points
- Couples Kconfig enablement to the `sf-pdma/Makefile` object list.
- Ensures the implementation can use `virt-dma` helpers without requiring users to discover those dependencies manually.

## Risks
- Because it uses `select`, enabling `SF_PDMA` forces in DMAengine support even if a minimal configuration wanted to avoid it.
- There is no architecture constraint here beyond `HAS_IOMEM`, so `COMPILE_TEST`-style builds may compile code for platforms that do not actually provide the controller.

## Test/Build Signals
- Build signal: `CONFIG_SF_PDMA=y/m` causes `sf-pdma.o` to be built; `CONFIG_SF_PDMA=n` excludes the driver entirely.
- Configuration signal: `make menuconfig` should show "Sifive PDMA controller driver" when `HAS_IOMEM` is available.

