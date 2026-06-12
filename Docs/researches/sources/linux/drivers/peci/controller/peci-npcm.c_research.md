# Research: sources/linux/drivers/peci/controller/peci-npcm.c

## Purpose
This file implements the Nuvoton NPCM PECI controller driver. It adapts NPCM PECI controller registers to the generic Linux PECI bus by registering a `struct peci_controller` whose transfer operation performs PECI transactions through MMIO registers and an interrupt-driven completion path.

## Important APIs/Data Structures
- `struct npcm_peci` stores the regmap, IRQ, clock, completion, transfer status, spinlock, timeout, parent device, and registered PECI controller.
- `npcm_peci_xfer()` is the controller `xfer` callback used by the PECI core.
- `npcm_peci_irq_handler()` records DONE/CRC/abort bits and completes pending transfers.
- `npcm_peci_init_ctrl()` enables the clock, parses `cmd-timeout-ms`, programs pull-down and bit-rate defaults, waits for idle, and enables DONE interrupts.
- `devm_peci_controller_add()` integrates the hardware controller with the common PECI bus.

## Control Flow
Probe allocates private state, maps the MMIO resource, wraps it in an 8-bit regmap, requests the IRQ, initializes synchronization primitives, initializes hardware, and registers the PECI controller. A transfer waits until `START_BUSY` is clear, writes target address and request lengths, writes command/data bytes, sets `START_BUSY`, waits for the IRQ completion, checks that the final status is exactly DONE, then reads response bytes from data registers.

## Dependencies
The driver depends on platform resources, device tree compatibles `nuvoton,npcm750-peci` and `nuvoton,npcm845-peci`, a reference clock, IRQ delivery, regmap MMIO helpers, and the PECI namespace exported by the bus core.

## Integration Points
The only PECI core integration is `npcm_ops.xfer`. `dev_get_drvdata(controller->dev.parent)` links the bus controller object back to `struct npcm_peci`. Device tree and platform driver binding expose the controller to board descriptions.

## Risks
Transfer success requires `priv->status == NPCM_PECI_CTRL_DONE`; DONE plus CRC or abort is treated as I/O failure, which is appropriate but makes status bit handling sensitive. The lock covers request register programming and status consumption, while completion wait happens unlocked; IRQ/status ordering is therefore central to correctness. Length fields are masked to 7 bits, so callers rely on PECI request buffer limits and controller capability alignment. Timeout defaults are conservative but bad firmware properties can alter transaction behavior until sanitized.

## Test/Build Signals
Build coverage requires the NPCM PECI controller Kconfig path and `MODULE_IMPORT_NS("PECI")` resolution. Runtime signals include successful platform probe, `peci-*` bus registration, device scan results, dynamic debug TX/RX dumps, timeout logs, and interrupt-driven completion under real PECI traffic.
