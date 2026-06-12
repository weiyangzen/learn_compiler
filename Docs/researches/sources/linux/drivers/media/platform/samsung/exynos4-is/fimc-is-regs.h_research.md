# Research: sources/linux/drivers/media/platform/samsung/exynos4-is/fimc-is-regs.h

## Purpose
This header defines FIMC-IS MCUCTL and PMU ISP register offsets, bit helpers, and prototypes for the register/mailbox interface.

## Important APIs/data structures
Key definitions include `REG_WDT_ISP`, `MCUCTL_BASE`, MCU control, boot base, interrupt generation/clear/mask/status registers, ISSR shared-register offsets, PMU ISP ARM configuration/status/option offsets, and bit helpers such as `INTGR0_INTGD()` and `INTMSR0_GET_INTMSD()`. It declares the register-layer functions implemented in `fimc-is-regs.c`.

## Control flow
There is no executable flow. The register constants encode the sequence used by the implementation: wait for mailbox status, write ISSR command arguments, generate host-to-ISP interrupt, and clear firmware-to-host interrupts.

## Dependencies
The prototypes require `struct fimc_is` and `bool` from including files. It is included by `fimc-is.h`, `fimc-is.c`, `fimc-is-regs.c`, and parameter/ISP code.

## Integration points
The MMIO wrapper in `fimc-is.h` uses these offsets. The FIMC-IS platform driver maps the MCUCTL and PMU regions and all firmware commands depend on these definitions.

## Risks
Register offsets are hardware-specific and must match Exynos4x12 FIMC-IS. Incorrect ISSR numbering or interrupt bit macros can block all firmware communication. Some comments use one-based names like ISSR(1) while macros are zero-indexed as `MCUCTL_REG_ISSR(__n)`, so call sites need care.

## Test/build signals
Build signals are successful register-layer compilation. Runtime signals include observable interrupts, mailbox readiness, Cortex-A5 boot, and successful command/reply transactions.
