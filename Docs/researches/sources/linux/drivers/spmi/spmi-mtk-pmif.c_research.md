# Research: sources/linux/drivers/spmi/spmi-mtk-pmif.c

## Purpose
This file implements the MediaTek PMIF-backed SPMI controller driver. It supports multiple MediaTek SoC register layouts, optional multi-bus SPMI v2 topology, SPMI command/read/write callbacks, clock management, and a chained IRQ/domain path for SPMI v2 remote-control-system interrupts.

## Important APIs/data structures
`struct pmif` is the top-level driver state containing up to two `struct pmif_bus` instances, selected software-interface channel register IDs, and matched `struct pmif_data`. `struct pmif_bus` stores PMIF and SPMI master MMIO bases, the SPMI controller, IRQ domain and parent IRQ, clocks, SID IRQ bounds, enabled SID bitmap, and a raw spinlock. `struct pmif_data` describes SoC-specific PMIF register tables, SPMI master register tables, software channel number, SPMI version, and number of SPMI buses. `struct ch_reg` stores the selected software-interface status/data/send/ready register IDs.

Important functions are `pmif_arb_cmd()`, `pmif_spmi_read_cmd()`, `pmif_spmi_write_cmd()`, IRQ handlers/chip/domain callbacks, `mtk_spmi_irq_init()`, `mtk_spmi_irq_remove()`, `mtk_spmi_bus_probe()`, `mtk_spmi_probe()`, and `mtk_spmi_remove()`. Register tables cover `mt6873`, `mt8195`, and `mt8196`-style layouts.

## Control flow
Platform probe allocates `struct pmif`, obtains match data, stores it as platform driver data, and probes either the root node as a single bus or available child nodes named `"spmi"` for multi-bus SoCs. After bus setup it derives the selected software-interface channel registers by adding `PMIF_CHAN_OFFSET * soc_chan` to the SWINF0 register IDs.

Each bus probe determines the bus ID from an OF alias when the SoC has multiple buses, allocates an SPMI controller, maps `"pmif"` and `"spmimst"` register resources by `reg-names`, obtains and enables three clocks, initializes optional IRQ support, assigns SPMI callbacks, names the controller `spmi-%d`, initializes the raw spinlock, registers the controller, and installs a chained IRQ handler if an IRQ domain exists. Error paths remove IRQ resources, disable clocks, and put clock references.

SPMI read/write callbacks validate the slave ID and length, translate SPMI opcodes into PMIF command classes, serialize on the bus raw spinlock, wait for the software-interface FSM to become idle, and then issue a command through the selected SWINF channel. Reads wait for the FSM to reach valid-clear state, read the data register, write the ready/valid-clear register, and copy up to four bytes to the caller. Writes copy up to four bytes into a 32-bit word, write the data register, send a write command, and return after issuing it. `pmif_arb_cmd()` handles reset/sleep/shutdown/wakeup style SPMI commands through `SPMI_OP_ST_CTRL` and polls `SPMI_OP_ST_STA`.

For SPMI v2 IRQs, initialization obtains the named `"rcs"` interrupt, creates a tree IRQ domain, and clears pending slave interrupt registers. Firmware IRQ translation maps the first interrupt specifier cell to the SPMI SID and ignores the per-device interrupt number because the controller only reports which SID asserted. The chained handler scans SID banks, checks enabled SIDs, and dispatches through `generic_handle_domain_irq_safe()`. The IRQ chip acks by writing the SID bank mask back to the relevant SPMI slave interrupt register and manages an enabled-SID bitmap in software.

## Dependencies
The driver depends on platform/OF APIs, SPMI framework and devres allocation, MMIO accessors, `readl_poll_timeout_atomic()`, clocks and bulk clock helpers, raw spinlocks, IRQ domains, chained IRQ handling, firmware IRQ spec parsing, module platform-driver helpers, and SoC match data from the OF table.

## Integration points
Device tree supplies compatibles `"mediatek,mt6873-spmi"`, `"mediatek,mt8195-spmi"`, and `"mediatek,mt8196-spmi"`, register names `"pmif"` and `"spmimst"`, three named clocks, optional child `"spmi"` bus nodes and aliases for multi-bus SoCs, and optional `"rcs"` IRQ resources for SPMI v2. The SPMI core invokes the `cmd`, `read_cmd`, and `write_cmd` callbacks for SPMI devices below each registered controller. IRQ consumers below the SPMI bus receive Linux IRQs through the created IRQ domain.

## Risks
The software-interface channel fields in `struct pmif` are initialized after bus probing, while controller registration can make callbacks available; if callbacks are invoked before probe finishes, channel IDs may still be zero. The write path initializes `u32 wdata` with `memcpy(&wdata, buf, len)` without clearing all four bytes first, so shorter writes can carry uninitialized high bytes into the data register unless hardware ignores them. `pmif_arb_cmd()` polls for `SPMI_OP_ST_BUSY` becoming set rather than clear, so its success condition should be checked against hardware documentation. Multi-bus probing increments `cur_bus` without an explicit bound against `PMIF_MAX_BUSES`. IRQ dispatch computes `bank = bit / 7`, which is unusual for four 8-bit SID banks and deserves review against the register layout.

## Test/build signals
Build coverage requires `CONFIG_SPMI_MTK_PMIF`, `ARCH_MEDIATEK || COMPILE_TEST`, clock APIs, IRQ-domain APIs, OF, and the SPMI framework. Runtime signals include successful match-data selection for all three compatibles, correct MMIO mapping by `reg-names`, all three clocks enabling and later disabling, controller registration for single- and multi-bus layouts, SWINF idle/valid-clear polling success and timeout diagnostics, four-byte read/write limits, reset/sleep/shutdown/wakeup command behavior, SPMI v2 `"rcs"` IRQ domain creation, chained IRQ dispatch for enabled SIDs, and clean remove paths that unregister controllers, remove IRQ domains, and release clocks.
