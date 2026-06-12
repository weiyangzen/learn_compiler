# Research: sources/linux/drivers/media/rc/img-ir/img-ir-core.c

## Purpose
This file is the platform-driver core for the ImgTec IR decoder block. It manages resources, clocks, IRQ dispatch, raw/hardware submodule setup, identification, removal, and PM operation binding.

## Important APIs/Data Structures
The driver operates on `struct img_ir_priv` from `img-ir.h`, which includes register base, clocks, spinlock, IRQ, and raw/hardware sub-state. Important functions are `img_ir_isr`, `img_ir_setup`, `img_ir_ident`, `img_ir_probe`, and `img_ir_remove`. It calls submodule hooks such as `img_ir_probe_raw`, `img_ir_probe_hw`, `img_ir_setup_raw`, `img_ir_setup_hw`, `img_ir_isr_raw`, and `img_ir_isr_hw`.

## Control Flow
Probe obtains IRQ and MMIO resources, allocates private state, gets optional core and sys clocks, enables the sys clock before register access, probes raw and hardware submodules, requests the IRQ, identifies the core revision and enabled modes, disables interrupts, sets up raw/hardware blocks, and enables the core clock if present. The ISR locks, reads and clears IRQ status before data handling, masks status with enabled IRQs, dispatches edge IRQs to raw mode when enabled, dispatches data/match IRQs to hardware mode when enabled, then unlocks. Remove frees IRQs, removes submodules, and disables clocks.

## Dependencies
It depends on platform device resources, MMIO, interrupts, spinlocks, clocks, module platform-driver helpers, and the local ImgTec IR register/helper header.

## Integration Points
The OF compatible string is `img,ir-rev1`. Raw and hardware decode implementations are linked conditionally by the ImgTec Makefile, and PM hooks are provided through `img_ir_suspend`/`img_ir_resume`.

## Risks
IRQ status must be cleared before reading decoded data per hardware comment; changing that ordering can break interrupt handling. Both raw and hardware probe can fail, but probe only aborts when both fail, so partial-mode cleanup must stay correct. Clock enable/disable ordering matters because register access requires the sys clock.

## Test/Build Signals
Build under `CONFIG_IR_IMG` with raw/hardware combinations. Runtime validation should check OF probe, clock handling, IRQ dispatch for raw edges and hardware data, core revision logs, suspend/resume hooks, and clean remove with both submodules.
