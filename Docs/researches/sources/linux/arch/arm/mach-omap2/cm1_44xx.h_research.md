# Research: sources/linux/arch/arm/mach-omap2/cm1_44xx.h

## Purpose
This auto-generated header defines the OMAP44xx CM1 base address, instance offsets, and per-instance clockdomain offsets. It is part of the register-address layer used by OMAP4 clock-management code.

## Important APIs/Data Structures
The important interface is the macro set: `OMAP4430_CM1_BASE`, `OMAP44XX_CM1_REGADDR(inst, reg)`, instance offsets such as `OMAP4430_CM1_MPU_INST` and `OMAP4430_CM1_ABE_INST`, and clockdomain offsets like `OMAP4430_CM1_MPU_MPU_CDOFFS`.

## Control Flow
There is no executable flow. Consumers derive absolute addresses or register offsets by combining these macros with partition base mappings.

## Dependencies
The header assumes `OMAP2_L4_IO_ADDRESS` is available from the broader OMAP platform headers. It is consumed by OMAP4 CM code such as `cminst44xx.c` and by any OMAP44xx clockdomain data that needs CM1 offsets.

## Integration Points
It integrates with `cminst44xx.c`, which needs CM1 instance offsets for direct register access, and with OMAP4/DRA7-style clockdomain descriptions that store `.cm_inst` and `.clkdm_offs` values originating from headers like this one.

## Risks
Incorrect instance or clockdomain offsets will misaddress PRCM registers while still compiling cleanly. The file comment already notes naming inconsistency around OMAP4/OMAP44xx/OMAP4430, which increases maintenance friction.

## Test/Build Signals
There are no tests in the header. Build signals are successful inclusion in OMAP4 CM code. Runtime signals are correct CM1 register accesses during module and clockdomain operations.
