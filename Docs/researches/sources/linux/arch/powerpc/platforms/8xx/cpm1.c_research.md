# Research: sources/linux/arch/powerpc/platforms/8xx/cpm1.c

## Purpose
`sources/linux/arch/powerpc/platforms/8xx/cpm1.c` is the core support layer for the MPC8xx Communication Processor Module (CPM1). It owns CPM reset/command sequencing, baud-rate and pinmux helpers, and optional GPIO integration, so higher-level 8xx board files and device drivers can reuse one hardware-management implementation.

## Important APIs/Data Structures
Key entry points are `cpm_reset`, `cpm_command`, `cpm_setbrg`, `cpm1_set_pin32`, `cpm1_set_pin16`, `cpm1_set_pin`, `cpm1_clk_setup`, `cpm1_gpio16_save_regs`, `cpm1_gpio16_get`, `__cpm1_gpio16_set`, .... Symbols exported to other compilation units are `cpm_command`, `cpm_setbrg`. Important local data structures include `cpm_ioport16`, `cpm_ioport32b`, `cpm_ioport32e`, `cpm1_gpio16_chip`, `gpio_chip`, `device`, `device_node`, `cpm1_gpio32_chip`. Prominent macros/constants are `CPM_MAP_SIZE`, `MAX_CR_CMD_LOOPS`, `BRG_INT_CLK`, `BRG_UART_CLK`, `BRG_UART_CLK_DIV16`. Direct header coupling is visible through includes such as `linux/errno.h`, `linux/sched.h`, `linux/kernel.h`, `linux/dma-mapping.h`, `linux/param.h`, `linux/string.h`, `linux/mm.h`, `linux/interrupt.h`, ....

## Control Flow
Early platform code calls `cpm_reset()`, which resets the CPM block and optionally loads microcode. After that, board files and drivers call helpers such as `cpm_command()`, `cpm_setbrg()`, `cpm1_set_pin()`, `cpm1_clk_setup()`, and the optional GPIO registration routines to manipulate shared CPM resources.

## Dependencies
Compile-time dependencies include `linux/errno.h`, `linux/sched.h`, `linux/kernel.h`, `linux/dma-mapping.h`, `linux/param.h`, `linux/string.h`, `linux/mm.h`, `linux/interrupt.h`, `linux/irq.h`, `linux/module.h`, .... Visible config gates include `CONFIG_8xx_GPIO`, `CONFIG_PPC_EARLY_DEBUG_CPM`, `CONFIG_UCODE_PATCH`. Device-tree bindings or compatible strings referenced directly include `fsl,cpm1-gpio-irq-mask`.

## Integration Points
Integration is visible through init hooks  and exported interfaces `cpm_command`, `cpm_setbrg`.

## Risks
CPM state is shared by multiple peripherals, so a wrong command, clock route, or pin assignment can create non-local regressions across serial, network, and GPIO consumers. Because the code directly manages dual-ported RAM and command registers, failures can be timing-sensitive and difficult to diagnose after boot.

## Test/Build Signals
Relevant compile-time gates include `CONFIG_8xx_GPIO`, `CONFIG_PPC_EARLY_DEBUG_CPM`, `CONFIG_UCODE_PATCH`. There are no dedicated selftests in the file itself, so practical verification comes from successful compilation, symbol registration, and board boot logs showing the expected machine, IRQ, or device initialization path.
