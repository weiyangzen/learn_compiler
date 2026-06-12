# Research: sources/linux/drivers/parisc/wax.c

## Purpose

This file is the PA-RISC WAX bus adapter driver. It registers a `parisc_driver` for WAX bus adapters, initializes the WAX GSC interrupt controller state, claims the fixed GSC interrupt line used by WAX, and assigns child-device interrupt lines for known onboard devices behind or near the WAX ASIC.

## Important APIs/Data Structures

- `wax_tbl` matches PA-RISC bus-adapter devices with `HPHW_BA` and sversion `0x0008e`.
- `wax_driver` binds the table to `wax_init_chip()` through the PA-RISC driver core.
- `struct gsc_asic` holds WAX state such as `name`, `hpa`, `version`, claimed GSC IRQ data, and the external interrupt message (`eim`).
- `wax_choose_irq()` maps selected child `parisc_device` sversion values to WAX interrupt inputs and optional auxiliary IRQs.
- `wax_init_irq()` clears WAX interrupt masking and pending interrupt state through GSC register offsets from `gsc.h`.

## Control Flow

- `wax_init()` is an `arch_initcall()` that registers `wax_driver`.
- When a matching device probes, `wax_init_chip()` allocates and initializes `struct gsc_asic`, records the hardware physical address, and calls `wax_init_irq()` to mask and clear WAX interrupts.
- The driver claims hardcoded GSC IRQ `7` through `gsc_claim_irq()`, builds `wax->eim`, and installs `gsc_asic_intr` with `request_irq()`.
- After enabling child interrupts via `OFFSET_IAR`, it delegates common setup to `gsc_common_setup()`.
- `gsc_fixup_irqs()` is then applied to the WAX device subtree and, for 715-class topology where WAX EISA is a sibling rather than a child, also to the parent.

## Dependencies

- PA-RISC bus and hardware APIs from `<asm/hardware.h>` and `<asm/io.h>`.
- GSC support from local `gsc.h`, including interrupt claim, register offsets, common setup, and IRQ fixup helpers.
- Kernel allocation, initcall, module metadata, and IRQ APIs.

## Integration Points

- Integrates with the PA-RISC device model through `register_parisc_driver()`.
- Provides interrupt routing required by child devices with sversion `0x73` (i8042), `0x8c` (serial), and `0x90` (EISA).
- Shares the generic GSC ASIC interrupt handler and setup path used by other PA-RISC bus adapters.

## Risks

- IRQ mapping is hardcoded and only handles known sversion values; unknown child devices are silently left unchanged.
- If `gsc_common_setup()` fails after `request_irq()`, the current error path frees the WAX allocation but does not explicitly free the IRQ.
- The parent fixup path assumes `parisc_parent(dev)` returns a valid parent.
- Reset writes for onboard devices are intentionally disabled, so the driver relies on firmware initialization.

## Test/Build Signals

- Build signal: requires PA-RISC GSC definitions and the `struct gsc_asic` contract from `gsc.h`.
- Probe signal: successful detection logs `wax at 0x... found.` and child devices receive assigned IRQs.
- Failure signals include `cannot get GSC irq`, `request_irq()` errors, or missing IRQs on WAX-attached serial, i8042, or EISA devices.
