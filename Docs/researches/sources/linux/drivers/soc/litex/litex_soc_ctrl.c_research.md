# Research: sources/linux/drivers/soc/litex/litex_soc_ctrl.c

## Purpose
This file implements the LiteX SoC Controller driver. It verifies CSR access through a scratch register and registers a restart handler that writes the reset register.

## Important APIs and Data Structures
`litex_check_csr_access` validates read/write access using `litex_read32` and `litex_write32`. `struct litex_soc_ctrl_device` stores the mapped base address. `litex_reset_handler` writes `RESET_REG_VALUE` to the reset register and is registered via `devm_register_restart_handler`.

## Control Flow
Probe allocates state, maps the controller resource, runs the CSR scratch register test, then registers the restart handler. The scratch test panics if the initial value or written test value cannot be read back, restores the original value, and logs initialization.

## Dependencies
The driver depends on `linux/litex.h` accessors, OF/platform device support, MMIO mapping, and the sys-off restart framework. It matches `litex,soc-controller`.

## Integration Points
It provides basic validation for LiteX CSR access used by other LiteX drivers and integrates reset support with the kernel restart path.

## Risks
CSR mismatch deliberately panics the system because it indicates a broken LiteX design or endianness mismatch. The restart handler warns but does not fail probe if registration fails, leaving the controller usable but without restart integration.

## Test and Build Signals
Build with `CONFIG_LITEX_SOC_CONTROLLER`. Runtime signals include successful scratch read/write/restore, initialization log, and reset register write when the restart handler is invoked.
